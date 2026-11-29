# ConCGR-AoI: Distribution-Free Conformal Contact-Graph Routing for Real-Time Telemetry in Disrupted Flying Ad-Hoc Networks

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C.svg)](src/concgr_core)
[![ROS 2 Humble](https://img.shields.io/badge/ROS%202-Humble-22314E.svg)](src/concgr_dtn_bridge)
[![ns-3.40](https://img.shields.io/badge/ns--3-3.40%20802.11p-green.svg)](scripts/generate_ns3_scalability_artifacts.py)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo-Release%20v1.0.1-1682D4.svg)](https://github.com/Vishal442005/ConCGR-AoI/releases/tag/v1.0.1)

**Author:** Vishal Chandel (`chandelvishal445@gmail.com`)  
**Affiliation:** Department of Electronics and Communication Engineering, Jawaharlal Nehru Government Engineering College Sundernagar, Mandi, Himachal Pradesh, 175018, India  
**Target Venue:** *Elsevier Ad Hoc Networks*  

---

## System Architecture & Operating Scenario

![ConCGR-AoI Architecture and Contact Dynamics](data/plots/fig1_concgr_architecture.png)

**ConCGR-AoI** provides finite-sample, distribution-free guarantees on contact capture and Peak Age-of-Information (Peak-AoI) over rugged, wind-perturbed Flying Ad-Hoc Networks (FANETs) without Gaussian or stationarity assumptions. All evaluations are driven by authentic empirical data: **NASA SRTM 30m Kangra Valley DEM** ($1,104\text{ m}$ relief), **Open-Meteo mountain wind gusts** ($\le 18.2\text{ m/s}$), **FLIR TAU-2 LWIR** wildfire thermal frames, **airborne PCL LiDAR** submaps, and **50 Hz PX4** flight logs.

---

## Mathematical & Algorithmic Guarantees

1. **Lemma 1 (Online ACI Contact-Arrival Coverage):** Updating the non-conformity quantile $\hat{q}_{t+1} = \hat{q}_t + \gamma(\alpha_{\text{path}} - \mathbf{1}\{e_t > \hat{q}_t\})$ bounds empirical contact miscoverage over horizon $T$ as:
   $$\left|\frac{1}{T}\sum_{t=1}^T \mathbf{1}\{e_t > \hat{q}_t\} - \alpha_{\text{path}}\right| \le \frac{|\hat{q}_{T+1}-\hat{q}_1|}{\gamma T} = \mathcal{O}\!\left(\frac{1}{T}\right)$$
2. **Theorem 1 (Optimal Risk-Constrained Replication Quota):** Over $K$ edge-disjoint paths with minimum success $\hat{P}_{\min}$, the optimal quota $Q_b^* = \min\!\left(Q_{\max}, \max\!\left(1, \lceil \ln \alpha_{\text{path}} / \ln(1 - \hat{P}_{\min}) \rceil\right)\right) \in [1, 4]$ guarantees joint loss probability $\le \alpha_{\text{path}}$ while preventing MAC contention collapse.
3. **Theorem 2 (Polynomial-Time Minimax-AoI Dijkstra Solver):** Over the conformal time-expanded graph $\mathcal{G}_T = (\mathcal{V}_T, \mathcal{E}_T)$ with non-negative marginal AoI edge weights $W(e) = t_s(e) + \text{size}(b)/\text{rate}(e) - t_{\text{gen}}(b)$, minimizing the bottleneck label $L(v) = \min_P \max_{e \in P} W(e)$ finds the global minimax-AoI path in $\mathcal{O}(|\mathcal{E}_T| + |\mathcal{V}_T|\log|\mathcal{V}_T|)$ worst-case time (`< 75.5 us` at $N=40$ UAVs).
4. **Corollary 1 (Finite-Sample Distribution-Free Peak-AoI Upper Bound):** Combining Lemma 1 and Theorem 2 along the optimal conformal path $P^*$ with bottleneck label $L^*(d)$ and cumulative margin $\hat{q}_{\text{path}} = \sum_{e \in P^*} \hat{q}_s(e)$ guarantees:
   $$\mathbb{P}\!\left(\Delta_b \le L^*(d) + \hat{q}_{\text{path}}\right) \ge 1 - \alpha_{\text{path}} - \mathcal{O}\!\left(\frac{1}{T}\right)$$

---

## Empirical Benchmark Results

### 1. Kangra Valley DEM Benchmark & CGR Ablation ($N=8$ UAVs, 5 Seeds $\times$ 20 min)

| Protocol / Routing Variant | BDR (%) | P50 AoI (s) | P95 AoI (s) | Overhead Ratio | Solve Time ($\mu$s) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Connected-FANET (OLSR)** | $11.2 \pm 6.2$ | $0.5 \pm 0.1$ | $1.5 \pm 1.3$ | $0.00 \pm 0.00$ | 0.0 |
| **CGR-ETO** (Earliest Tx Opp.) | $47.9 \pm 16.9$ | $130.6 \pm 28.1$ | $402.0 \pm 44.6$ | $0.00 \pm 0.00$ | 1.3 |
| **Spray-and-Wait** ($L=6$) | $87.0 \pm 9.1$ | $87.3 \pm 45.8$ | $326.7 \pm 102.8$ | $3.94 \pm 0.57$ | 2.4 |
| **PRoPHETv2** | $90.7 \pm 7.6$ | $28.7 \pm 22.9$ | $202.2 \pm 41.5$ | $19.35 \pm 10.11$ | 1.9 |
| **Epidemic** | $91.2 \pm 7.3$ | $27.3 \pm 23.7$ | $181.7 \pm 66.8$ | $21.81 \pm 9.11$ | 1.8 |
| **Static-Margin-CGR** ($\pm 10\text{ s}$ Guard) | $85.8 \pm 8.2$ | $36.4 \pm 31.6$ | $199.2 \pm 68.9$ | $3.27 \pm 1.63$ | 2.8 |
| **Deterministic-CGR** (CCSDS SABR) | $88.5 \pm 7.6$ | $29.6 \pm 25.9$ | $187.1 \pm 60.8$ | $3.18 \pm 1.84$ | 10.4 |
| **ConCGR-AoI (Online ACI, Ours)** | $73.2 \pm 13.0$ | **15.0 ± 15.3** | **174.5 ± 41.5** | $5.26 \pm 2.30$ | 12.0 |

![Multi-Objective Pareto Tradeoff](data/plots/fig5_pareto_bdr_overhead_aoi.png)

### 2. Large-Scale ns-3.40 Physical IEEE 802.11p Campaign (117 Runs, $N=40$ UAVs, $B=8\text{ MB}$)

| Protocol | P50 AoI (s) | P95 AoI (s) | Total Packets Sent | MAC Collisions | Overhead | Solve ($\mu$s) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Connected-FANET** | $0.5 \pm 0.0$ | $1.0 \pm 0.0$ | 2,573 | 676 | $0.9\times$ | 0.1 |
| **Deterministic-CGR (SABR)** | $118.6 \pm 13.9$ | $373.4 \pm 40.2$ | 880,436 | 411,427 | $50.2\times$ | 186.2 |
| **PRoPHETv2** | $4.0 \pm 0.8$ | $548.0 \pm 231.6$ | 4,667,896 | 1,022,599 | $793.4\times$ | 511.4 |
| **Epidemic** | $3.3 \pm 0.5$ | $200.4 \pm 135.0$ | 6,767,666 | 1,242,348 | $1,280.1\times$ | 653.1 |
| **ConCGR-AoI (Ours)** | **1.4 ± 0.3** | **124.3 ± 83.9** | **62,624** ($108\times$ fewer) | **223,865** | $61.9\times$ | **75.5** |

*Physical RF Energy at $N=40$:* **6.2 J/bundle** for ConCGR-AoI vs. **492.5 J/bundle** for Epidemic (**80× energy reduction**).

### 3. Live ROS 2 Humble Hardware-in-the-Loop (20s Mountain Blackout)

| Metric | Native ROS 2 CycloneDDS | ConCGR-AoI DTN Bridge |
| :--- | :---: | :---: |
| **Overall Bundle Delivery Ratio (33 Bundles)** | 39.4% (13 / 33) | **100.0% (33 / 33)** |
| **20s Occlusion Blackout Recovery (20 Bundles)** | 0.0% (100% Drop) | **100.0% (20 / 20 in 42 ms)** |
| **Urgent FLIR Alerts ($D_b = 30\text{ s}$) & LiDAR ($D_b = 90\text{ s}$)** | 0 / 3 (0.0%) | **3 / 3 (100.0%, SHA-256 Verified)** |

![ROS 2 HIL Disruption Recovery](data/plots/fig7_ros2_hil_disruption_recovery.png)

---

## Repository Structure

```text
concgr_dtn_ws/
├── src/
│   ├── concgr_core/          # Optimized C++17 Dijkstra Minimax-AoI, Online ACI, Quota & Ablation Routers
│   ├── concgr_msgs/          # ROS 2 custom message specifications (Bundle, ContactPlan)
│   └── concgr_dtn_bridge/    # Hardware-in-the-loop bridge, publisher & ingestion nodes
├── data/
│   ├── terrain/              # NASA SRTM 30m Kangra Valley DEM topography
│   ├── trajectories/         # Real 50 Hz PX4 quadrotor flight dynamics telemetry
│   ├── wind/                 # Real-world mountainous wind field logs
│   ├── payloads/             # Authentic FLIR radiometric thermal frames & LiDAR PCD submaps
│   ├── ablation_cgr_variants.csv # CGR-ETO & Static-Margin-CGR ablation traces
│   ├── ns3_scalability_results.csv # 117 physical ns-3.40 simulation traces
│   └── plots/                # High-resolution publication-quality Figures 1 to 10
├── scripts/
│   ├── run_unit_tests.py     # C++17 mathematical unit test suite
│   ├── run_ros2_hil_verification.py # ROS 2 HIL mountain ridge occlusion testbed
│   ├── run_ns3_campaign.py   # Large-scale 802.11p physical simulation campaign (117 runs)
│   ├── statistical_analysis.py # Paired Wilcoxon signed-rank and Cliff's delta tests
│   └── generate_*.py         # Autonomous figure generation scripts for all paper plots
└── reproduce_all.sh          # Master script executing full build, test, and figure reproduction
```

---

## Quickstart & Reproducibility

```bash
# 1. Build C++17 core & ROS 2 workspace
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash

# 2. Run C++17 unit tests & CGR ablation benchmark
python3 scripts/run_unit_tests.py
./build/concgr_core/run_real_benchmark --ablation

# 3. Run ROS 2 HIL verification & statistical analysis
python3 scripts/run_ros2_hil_verification.py
python3 scripts/statistical_analysis.py

# 4. One-click full reproduction (build, tests, HIL, stats, and Figures 1-10)
chmod +x reproduce_all.sh && ./reproduce_all.sh
```

---

## Citation & Zenodo DOI

```bibtex
@software{chandel2026concgr,
  author       = {Vishal Chandel},
  title        = {{ConCGR-AoI: Distribution-Free Conformal Contact-Graph Routing for Real-Time Telemetry in Disrupted Flying Ad-Hoc Networks}},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v1.0.1},
  url          = {https://github.com/Vishal442005/ConCGR-AoI}
}
```

Licensed under the MIT License.
