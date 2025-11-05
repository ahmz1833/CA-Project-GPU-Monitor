# Computer Architecture - Project 9  
### GPU Resource Monitoring System  
**Spring 2025 — Dr. Hossein Asadi**  

**Team Members:** Amirhossein Mohammadzadeh, Mahbod Khalati, AmirMahdi Tahmasbi, Mahdyar Mostashar  
**Project Supervisor:** Mr. Sadaqatgoo  

---

## Introduction  

In this project, we designed and implemented an **intelligent GPU resource monitoring system** with the following objectives:  

- **Extract** GPU metrics such as utilization, memory usage, temperature, and fan speed.  
- **Store** metrics periodically in a data structure or database for later analysis.  
- **Display** GPU status in real time:  
  - via a **web dashboard** (Grafana),  
  - via a **terminal interface** (curses),  
  - via a **desktop application** (PySide6).  
- **Alerting system:** issue warnings in dashboards and via **email notifications** if critical conditions persist beyond a threshold.  
- **Scalable and remote-capable** architecture.  
- **Multi-GPU support** on a single system.  

To achieve these goals, we built a **flexible microservice-based architecture** using **Docker** wherever possible.  
At its core lies a **data collection engine** (based on `nvml`, `simulation`, and `bash`—the latter combining `nvidia-smi` and `dcgmi`) and an **API server** that exposes collected data via REST API calls. This architecture enables both remote access and containerized deployment of system components.  

---

## Project Architecture  

![Architecture](./images/2_architecture.png)

The overall architecture consists of several main modules:  

- **Core Module** (`core/`):  
  - `core.py` — the main engine producing JSON-formatted monitoring data using three different methods.  
  - `core_api.py` — a `FastAPI` server providing multiple endpoints for accessing the core via REST API.  
- **Logging and Monitoring** (`logging-monitoring/`):  
  - A **Prometheus** service for automated data collection, time-series storage, and rule evaluation.  
  - **Alertmanager** for email-based alert handling.  
  - A small **SQLite logger** script that periodically saves metrics locally and can export them as CSV via `csv_exporter.py`.  
- **Grafana Dashboard** for real-time visualization and historical log analysis.  
- **Terminal Dashboard** built with the `curses` library.  
- **Desktop Dashboard** developed using `PySide6`.  

---

## Core Engine and API  

### Overview  

The Python core engine collects and structures GPU-related data from the host system, producing a standard JSON output regardless of hardware configuration or GPU count.  

It can be executed directly in the terminal and supports three data collection modes based on command-line arguments.  

### Data Collection Methods  

#### 1. **NVML Library**  
Uses NVIDIA’s official **NVIDIA Management Library (NVML)** API for precise, low-level access to GPU data. This is the most accurate and comprehensive method, directly communicating with GPU drivers (except where DCGM offers additional insights).  

#### 2. **Bash Tools**  
Collects data using Linux command-line tools like `nvidia-smi` and `dcgmi`, with no dependency on higher-level libraries.  

#### 3. **Simulated Data**  
Generates artificial, randomized GPU data—useful when no physical GPU is available. The simulator assumes three GPUs and produces synthetic metrics for each.  

---

### FastAPI Server  

A `FastAPI`-based HTTP server exposes the core metrics through REST endpoints, enabling remote access, Prometheus scraping, and Dockerized integration.  

#### Main Endpoints  

- **`/gpu/list`** — lists all GPUs with static information  
- **`/gpu/metric`** — returns Prometheus-compatible dynamic metrics  
- **`/gpu/{gpu_uuid}`** — returns all details for a specific GPU  
- **`/gpu/{gpu_uuid}/static`** — static-only info for a specific GPU  
- **`/gpu/{gpu_uuid}/{key_path}`** — nested field access via path  

Each endpoint supports the `method` parameter (`nvml`, `bash`, or `sim`).  

#### Prometheus Metrics Endpoint  

The `/gpu/metric` endpoint is formatted for direct consumption by Prometheus and includes:  

- **Performance metrics:** power draw, temperature, clock frequencies, utilization  
- **Memory metrics:** used/total memory, memory usage percentage  
- **Health metrics:** numerical status (0=Healthy, 1=Caution, 2=Warning, 3=Critical)  
- **Advanced labels:** GPU UUID, name, index, and health state  

![](./images/3_metric.png)

---

## Monitoring, Logging, and Alerting Services  

### Prometheus  

Prometheus handles automated scraping and storage of metrics from the API.  
It runs in a dedicated Docker container and collects data periodically.  

**Prometheus Configuration:**  
- Config file: `prometheus/prometheus.yml`  
- Scrape interval: every 15 seconds  
- Target: `http://host.docker.internal:9555/gpu/metric`  
- Data retention: 15 days  

### Alertmanager Rules  

Alertmanager monitors Prometheus rules and sends notifications via email.  

**Alert Rules:**  
- **High temperature:** GPU > 80 °C  
- **High memory usage:** > 90% GPU memory  
- **Power anomaly:** sudden power draw variations  
- **Unhealthy state:** health != “Healthy”  

**Alertmanager Config:**  
- Sends email if the alert persists > 5 minutes  
- Groups alerts by GPU type  
- Supports `info`, `warning`, `critical` severities  

![](./images/4_email.png)

### SQLite Logger Script  

A standalone script also logs metrics locally to an SQLite database:  

- Polls API every minute  
- Saves data in `.db` file  
- Supports CSV export  
- Useful for offline backup or lightweight setups  

---

## Visualization Interfaces  

### Web Dashboard (Grafana)  

Grafana is used for advanced time-series visualization, alerting, and dashboard sharing.  
All dashboards and configurations are defined in JSON files for reproducibility and easy deployment.  

To fix duplicate GPU metrics in Prometheus time series, the following PromQL aggregation was used:

    sum by (gpu_name, instance, gpu_uuid) (metric_name)

This ensures unique visualization per GPU by grouping based on GPU name and UUID.  

![](./images/grafana.png)

---

### Desktop App (PySide6)  

A fully-featured **PySide6 desktop application** provides a visual and user-friendly GPU monitor with **light and dark themes**.  

#### Home Page  

The user enters an API link to fetch structured GPU data.  
Each GPU is displayed as a **card** showing:  

- GPU name (e.g., NVIDIA RTX 3080)  
- UUID  
- Health status (normal / warning / danger)  
- Button to view detailed info  

#### GPU Details Page  

Displays real-time dynamic metrics:  

- Temperature  
- Fan speed  
- Memory usage  
- GPU utilization  
- Clock frequency  

Charts (built with **matplotlib**) visualize trends over time.  

![](./images/5_2_qt.png)

#### Key Features  

- Light/Dark themes  
- Responsive UI  
- Live metric updates  
- Interactive charts  
- Multi-GPU support  

---

### Terminal Interface (TUI – curses-based)  

A **terminal-based monitoring tool** provides real-time remote observation of GPU status.  
It fetches Prometheus metrics via API using Python’s `requests` and parses them using regex.  

Data includes temperature, power usage, memory load, GPU frequency, health, and overall utilization.  
Visualized using **curses**, with color-coded panels and real-time updates.  

For quick GPU usage trends, Unicode-based mini-graphs are drawn using data from a short-term `deque` buffer.  

#### Views  

- **Overall View:** summary of all GPUs  
- **Detailed View:** per-GPU breakdown, accessible via key 'o'  

Detailed view uses **Unicode Braille characters** to display high-resolution trend graphs directly in the terminal, including:  

- GPU and memory clock frequencies  
- Power usage (Watts)  
- Active processes (PID and memory usage)  

#### Highlights  

- Works on **headless servers** (no GUI required)  
- **Lightweight** resource footprint  
- **Dual view modes** (overview & detailed)  
- **Advanced text-based visualization**  

![TUI Overall](./images/3_5_overall.png)  
![TUI Detailed](./images/3_5_detailed.png)

---

## DCGM Integration  

### What is DCGM?  

**DCGM (Data Center GPU Manager)** is an NVIDIA tool for managing and monitoring GPUs in data center environments.  

**Advantages:**  
- Advanced monitoring (more metrics than `nvidia-smi`)  
- Hardware health tests  
- Prometheus integration  
- Cluster support  
- Early fault detection  

### Challenges  

During development, DCGM posed several difficulties:  

- **Compatibility issues:** primarily supports Ubuntu/Debian, hard to install on Arch Linux  
- **Complex installation:** driver and CUDA dependencies  
- **Privilege requirements:** needs elevated access  

### Usage  

Despite the difficulties, we successfully compiled and ran DCGM via source and Snap packages.  

Example commands:

    # Discover GPUs
    dcgmi discovery -l

    # Health monitoring
    dcgmi health --list

    # Combine with nvidia-smi
    nvidia-smi && dcgmi health --list

**Hybrid Approach:**  

- `nvidia-smi` for fast, basic stats  
- `dcgmi` for deep health metrics  
- Combined JSON output for unified analysis  

![](./images/6_dcgm.png)

---

## Conclusion  

This project delivers a **comprehensive GPU monitoring system** with the following:  

### Key Features  

- Three data collection methods: **NVML**, **Bash (nvidia-smi/dcgmi)**, **Simulation**  
- RESTful **FastAPI** server for remote access  
- Automated monitoring with **Prometheus + Alertmanager**  
- Multiple frontends: **Grafana (web)**, **PySide6 (desktop)**, **Curses (terminal)**  

### Innovations  

- Unified **GPU health evaluation system** (Healthy / Caution / Warning / Critical)  
- **Microservice architecture** with Docker scalability  
- Advanced **Prometheus labeling** (name, UUID, health)  

### Applications  

Ideal for data centers, research environments, gaming/rendering setups, and crypto-mining systems.  

### Summary  

A successful microservice-based architecture combining **Python**, **FastAPI**, **Prometheus**, **Grafana**, and **Docker**, enabling robust and extensible GPU monitoring.  
Our experience with **DCGM** provided valuable insights into the trade-offs between performance, portability, and maintainability.  
