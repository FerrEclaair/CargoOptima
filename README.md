Tentu. Aku sudah cek isi project `fleet_optimizer` yang kamu upload. Ini bukan sekadar script Python, tetapi **Fleet Space Optimizer** dengan web interface untuk optimasi penempatan barang ke dalam armada truk menggunakan **3D Bin Packing**, termasuk pemilihan kombinasi armada dan estimasi penghematan biaya.

Aku buatkan README yang lebih cocok untuk **GitHub portfolio**, bukan README pendek seperti yang sekarang ada di project-mu.

# 🚚 Fleet Space Optimizer

An intelligent fleet and cargo loading optimization system designed to determine how goods can be efficiently packed into available trucks while considering **cargo dimensions, item weight, fleet capacity, truck availability, loading efficiency, and transportation cost**.

The project combines a **3D Bin Packing algorithm**, fleet combination optimization, interactive visualization, CSV-based shipment manifests, and cost estimation into a single web-based interface.

---

## 📌 Project Overview

In logistics operations, choosing the right truck and arranging goods efficiently can significantly affect transportation costs.

A common problem is:

> **How can we select the most suitable fleet and arrange as many goods as possible inside each truck while minimizing unused cargo space and transportation costs?**

Fleet Space Optimizer addresses this problem by:

* Analyzing the dimensions and weight of shipment items.
* Checking whether items can physically fit inside a truck.
* Testing different item orientations.
* Considering truck maximum weight capacity.
* Optimizing the spatial arrangement of items.
* Comparing different truck types.
* Supporting multiple available trucks.
* Calculating estimated transportation savings.
* Providing an interactive 3D visualization of the loading arrangement.

---

# ✨ Key Features

### 📦 1. 3D Cargo Packing

The system treats each truck as a 3D container and each shipment item as a 3D box.

The optimizer considers:

* Length
* Width
* Height
* Weight
* Item orientation
* Available cargo space
* Existing loaded items

Each item can be rotated into different orientations to find a suitable position.

---

### 🚛 2. Fleet Optimization

The system supports multiple truck types, including:

| Truck      | Cargo Size (L × W × H) | Max Weight |
| ---------- | ---------------------: | ---------: |
| Blind Van  |     240 × 160 × 130 cm |     800 kg |
| CDE Engkel |     300 × 160 × 170 cm |   2,000 kg |
| CDD Colt   |     425 × 185 × 190 cm |   4,000 kg |

The system can compare available trucks and determine which fleet configuration provides the most suitable solution.

---

### 🧮 3. Multi-Truck Optimization

When all items cannot fit into a single truck, the optimizer can explore combinations of available vehicles.

The system considers:

```text
Shipment Manifest
       │
       ▼
Available Fleet
       │
       ▼
3D Packing
       │
       ▼
Remaining Items
       │
       ▼
Next Truck
       │
       ▼
Final Fleet Plan
```

The goal is to load as many items as possible while efficiently utilizing the available fleet.

---

### ⚖️ 4. Weight Capacity Validation

The optimizer does not only consider physical space.

Every truck also has a maximum weight capacity.

For example:

```text
Truck Capacity = 2,000 kg

Current Load = 1,850 kg
New Item     = 250 kg

1,850 + 250 = 2,100 kg

❌ Item cannot be loaded
```

This prevents solutions that are spatially possible but exceed the truck's weight limit.

---

### 🔄 5. Multiple Item Orientations

Each item can be rotated into different orientations.

For an item with:

```text
Length × Width × Height
```

the optimizer evaluates possible rotations before deciding where the item should be placed.

This allows the system to discover arrangements that would not be possible if every item had a fixed orientation.

---

### 📐 6. Support Ratio

The optimizer includes a support-ratio constraint to prevent unrealistic loading arrangements.

Items placed above the floor must have sufficient support from items underneath them.

The current implementation requires approximately:

```text
Support Ratio ≥ 70%
```

This helps prevent objects from being placed in physically unrealistic "floating" positions.

---

### 📦 7. Space Utilization / Fill Rate

The system calculates how much of the truck's available volume is being utilized.

```text
Fill Rate =
Used Cargo Volume
────────────────── × 100%
Truck Volume
```

Example:

```text
Truck Volume       = 10,000,000 cm³
Used Cargo Volume  = 8,000,000 cm³

Fill Rate = 80%
```

---

### 💰 8. Cost & Savings Estimation

The system can estimate transportation cost and potential savings based on the number of trips required.

The application compares:

```text
Manual Loading
       VS
Optimized Loading
```

and estimates:

* Number of trips
* Trips saved
* Estimated cost saved

> Cost calculations in the demo are estimates and should be replaced with actual operational transportation costs for production use.

---

### 📄 9. CSV Manifest Upload

Users can upload a shipment manifest through CSV.

This allows the optimizer to process real or simulated shipment data instead of relying only on hard-coded items.

The web interface supports uploading a CSV manifest directly from the browser.

---

### 🚚 10. Custom Fleet Management

Users can manage their own fleet through the interface.

Fleet information can include:

* Truck name
* Length
* Width
* Height
* Maximum weight
* Transportation cost
* Number of vehicles owned
* Number of vehicles currently available

Fleet configurations are stored using browser `localStorage`.

---

### 🎨 11. Interactive Visualization

The web application provides an interactive visualization of the loading results.

Users can inspect:

* Truck configuration
* Loaded items
* Fill rate
* Fleet recommendations
* Loading arrangements
* Multiple truck solutions

The interface also includes visualization and animation controls to help demonstrate how the loading solution is constructed.

---

# 🧠 Optimization Approach

The project uses a combination of **3D Bin Packing heuristics** and multi-strategy optimization.

The main optimization process can be summarized as:

```text
1. Read shipment manifest
          ↓
2. Read available fleet
          ↓
3. Calculate item dimensions & volume
          ↓
4. Sort shipment items
          ↓
5. Generate possible orientations
          ↓
6. Test candidate positions
          ↓
7. Validate:
      • Dimensions
      • Weight
      • Collision
      • Support ratio
          ↓
8. Calculate packing score
          ↓
9. Select the best valid position
          ↓
10. Repeat for remaining items
          ↓
11. Compare different packing strategies
          ↓
12. Select the best solution
```

---

# 🔬 Packing Strategies

The optimizer evaluates several item-ordering strategies.

### Strategy 1 — Largest Volume First

Items with the largest volume are loaded first.

```python
sort by item volume descending
```

### Strategy 2 — Longest Dimension First

Items with the largest dimension are prioritized.

### Strategy 3 — Largest Footprint First

Items with the largest base area are prioritized.

### Strategy 4 — Tallest First

Items with the greatest height are prioritized.

The system compares the results and prioritizes:

```text
1. Number of items successfully loaded
2. Fill rate
3. Loading arrangement stability
```

This multi-start approach helps avoid relying on a single greedy ordering strategy.

---

# 🧩 Packing Score

Candidate positions are evaluated using a scoring system involving:

* Vertical layer
* Item height
* Depth
* Horizontal position
* Snugness / adjacency

The optimizer attempts to create compact arrangements while avoiding unnecessary empty spaces.

The system also provides a "snug" consideration that rewards items placed close to walls or neighboring items.

---

# 🗂️ Project Structure

```text
fleet_optimizer/
│
├── index.html
│       Main web interface
│
├── optimizer.js
│       Main JavaScript optimization engine
│       3D packing logic
│       Fleet optimization
│       Visualization
│       CSV processing
│
├── three.min.js
│       Three.js library for 3D visualization
│
├── dataset.py
│       Test dataset generation
│       Fleet definitions
│       Product catalog
│
├── engine.py
│       Python 3D Bin Packing engine
│       Uses py3dbp
│
├── run_optimizer.py
│       Python optimizer runner
│       Fleet comparison
│       Savings estimation
│
└── README.md
        Project documentation
```

---

# 🐍 Python Implementation

The project also includes a Python implementation using the `py3dbp` library.

The main Python components are:

### `dataset.py`

Responsible for generating:

* Shipment manifests
* Test items
* Fleet specifications

Example fleet definition:

```python
FLEET_TYPES = {
    "Blind Van": {
        "length": 240,
        "width": 160,
        "height": 130,
        "max_weight": 800
    },

    "CDE Engkel": {
        "length": 300,
        "width": 160,
        "height": 170,
        "max_weight": 2000
    },

    "CDD Colt": {
        "length": 425,
        "width": 185,
        "height": 190,
        "max_weight": 4000
    },
}
```

---

### `engine.py`

Provides the Python 3D bin-packing implementation using:

```text
py3dbp
```

The engine creates a truck container and places shipment items inside it.

It returns:

```python
{
    "persen_terisi": ...,
    "muat": ...,
    "tidak_muat": ...
}
```

---

### `run_optimizer.py`

Acts as the main Python demonstration script.

It:

1. Generates shipment data.
2. Tests every truck type.
3. Selects the best truck.
4. Calculates fill rate.
5. Estimates transportation savings.

Run it with:

```bash
python run_optimizer.py
```

---

# 🌐 Web Application

The main interface is implemented using:

```text
HTML
CSS
JavaScript
Three.js
```

The application runs directly in the browser.

The main interface contains three major areas:

```text
┌─────────────────────────────────────────────────────────┐
│                     Application Header                   │
├──────────────┬────────────────────────────┬─────────────┤
│              │                            │             │
│   Controls   │     3D Visualization       │   Results   │
│              │                            │             │
│   Manifest   │     Truck / Cargo          │   KPIs      │
│   Fleet      │     Visualization          │   Details   │
│   Settings   │                            │             │
│              │                            │             │
└──────────────┴────────────────────────────┴─────────────┘
```

---

# 🛠️ Technologies

| Technology   | Purpose                        |
| ------------ | ------------------------------ |
| HTML5        | Web structure                  |
| CSS3         | User interface                 |
| JavaScript   | Optimization engine            |
| Three.js     | 3D visualization               |
| Python       | Optimization backend / testing |
| py3dbp       | 3D bin packing                 |
| CSV          | Shipment manifest input        |
| LocalStorage | Persistent fleet configuration |

---

# 🚀 Installation

## 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd fleet_optimizer
```

---

## 2. Install Python Dependencies

Create a virtual environment if desired:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install the required Python package:

```bash
pip install py3dbp
```

---

# ▶️ Running the Python Optimizer

From the project directory:

```bash
python run_optimizer.py
```

The program will generate a test manifest and compare the available truck types.

Example output:

```text
=== PERBANDINGAN SEMUA TRUK ===
Blind Van      : XX.X% terisi
CDE Engkel     : XX.X% terisi
CDD Colt       : XX.X% terisi

>>> TRUK TERPILIH: CDE Engkel

Fill rate AI   : XX.X%
Fill rate manual: XX.X%

=== ESTIMASI PENGHEMATAN / MINGGU ===
Manual : XX trip
AI     : XX trip
Hemat  : XX trip
```

The exact results depend on the generated manifest and optimization configuration.

---

# 🌐 Running the Web Application

The web application does not require a backend server.

Simply open:

```text
index.html
```

in a modern web browser.

For a better development experience, it is recommended to use **VS Code Live Server** or another local HTTP server.

Example:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

---

# 📄 CSV Manifest

The web interface supports uploading shipment data through CSV.

A typical manifest should contain information equivalent to:

```text
id,name,length,width,height,weight
ITM-001,Lemari Kecil,120,80,60,35
ITM-002,Kotak Perkakas,60,40,35,15
ITM-003,Dus Dapur,50,50,50,12
```

Where:

| Column   | Description            |
| -------- | ---------------------- |
| `id`     | Unique item identifier |
| `name`   | Item name              |
| `length` | Item length in cm      |
| `width`  | Item width in cm       |
| `height` | Item height in cm      |
| `weight` | Item weight in kg      |

---

# 📊 Example Product Catalog

The included test dataset contains several types of shipment items:

| Product        |     Size (cm) | Weight |
| -------------- | ------------: | -----: |
| Lemari Kecil   | 120 × 80 × 60 |  35 kg |
| Kotak Perkakas |  60 × 40 × 35 |  15 kg |
| Dus Dapur      |  50 × 50 × 50 |  12 kg |
| Kursi Lipat    |  90 × 60 × 20 |  14 kg |
| Rak Besi       | 110 × 40 × 30 |  25 kg |
| Dus Elektronik |  45 × 35 × 30 |   6 kg |
| Cat 5L         |  40 × 40 × 35 |  24 kg |
| Pipa Panjang   | 150 × 20 × 20 |   8 kg |
| Dus Kecil      |  25 × 20 × 20 |   3 kg |
| Meja Knockdown | 130 × 70 × 15 |  22 kg |

---

# 💡 Business Use Case

This project demonstrates how algorithmic optimization can support logistics decision-making.

Potential applications include:

### E-commerce Logistics

Optimize truck selection for daily shipment batches.

### Moving Services

Determine the most efficient truck configuration for household goods.

### Warehouse Distribution

Plan vehicle loading before goods leave the warehouse.

### Retail Distribution

Optimize delivery routes based on shipment volume and vehicle capacity.

### Third-Party Logistics

Compare fleet availability and determine the most cost-efficient transportation plan.

---

# 📈 Potential Business Benefits

An optimized loading system can potentially help logistics companies:

* Reduce unused cargo space.
* Reduce unnecessary trips.
* Improve fleet utilization.
* Prevent vehicle overload.
* Improve loading consistency.
* Support transportation cost analysis.
* Provide a visual loading plan before dispatch.

---

# ⚠️ Limitations

This project is a prototype and several assumptions are simplified.

### Optimization

The system uses heuristic optimization rather than an exact global optimization algorithm.

Therefore, the result should be considered a **good feasible solution**, not necessarily the mathematical global optimum.

### Cost Estimation

Transportation costs in the demonstration are assumptions and should be replaced with actual company-specific costs.

### Physical Constraints

Real-world logistics may require additional constraints such as:

* Fragile items
* Weight distribution across axles
* Item stacking restrictions
* Hazardous materials
* Loading/unloading sequence
* Delivery stop sequence
* Driver restrictions
* Road restrictions
* Vehicle fuel consumption

These are not fully modeled in the current version.

---

# 🔮 Future Development

Potential improvements include:

* [ ] Real-time fleet availability from a database
* [ ] Route optimization
* [ ] Delivery sequence optimization
* [ ] Weight distribution / axle load optimization
* [ ] Fragile-item constraints
* [ ] Priority shipment handling
* [ ] Backend API
* [ ] User authentication
* [ ] Database integration
* [ ] Historical optimization analytics
* [ ] Optimization result export to PDF/Excel
* [ ] Actual transportation-cost integration
* [ ] Advanced metaheuristic optimization
* [ ] Machine learning-based demand prediction

---

# 👨‍💻 Project Role

**Role:** Algorithm / Optimization Developer & Frontend Developer

Main contributions:

* Designed the 3D cargo-loading optimization logic.
* Implemented item orientation handling.
* Implemented weight-capacity validation.
* Developed fleet comparison logic.
* Implemented multi-truck optimization.
* Developed packing heuristics and scoring.
* Built the interactive fleet management interface.
* Implemented CSV shipment-manifest processing.
* Developed 3D loading visualization.
* Implemented transportation cost and savings estimation.

---

# 🎯 Project Objective

The primary objective of Fleet Space Optimizer is to demonstrate how **algorithmic optimization and interactive visualization** can be combined to solve a practical logistics problem.

The project focuses on:

```text
Cargo Optimization
        +
Fleet Selection
        +
3D Bin Packing
        +
Cost Analysis
        +
Interactive Visualization
```

resulting in a decision-support tool for more efficient fleet utilization.

---

# 👥 Team

**Project:** Fleet Space Optimizer
**Team:** Ambatublow

---

## 📜 License

This project is intended for educational, academic, and portfolio purposes.
