# Infield_TEST_DMFB

Intelligent In-Field Testing for Digital Microfluidic Biochips using Reinforcement Learning

---

# Overview

Digital Microfluidic Biochips (DMFBs) are emerging as an important technology for biomedical applications such as: Clinical diagnostics, Drug discovery, DNA analysis, Point-of-care testing, Sample preparation etc.

DMFBs manipulate droplets dynamically over a 2D electrode array to perform biochemical operations. However, during long-term operation, defects such as: Electrode degradation, Dielectric breakdown, Actuation faults, Manufacturing defects etc, can affect chip reliability and bioassay correctness.

This project presents a Reinforcement Learning (RL)-based framework for efficient in-field testing of DMFBs. The RL agent learns optimal routing paths for test droplets while ensuring that ongoing bioassays are not disrupted.

After completion of the assay execution time, a greedy algorithm is used to:

- Cover all remaining uncovered footprints
- Route the test droplet safely to the sink position

This strategy improves routing efficiency while ensuring complete footprint coverage.

This repository contains the implementation used in our research work on RL-based in-field testing of DMFBs.

---

# Project Structure

```bash
Infield_TEST_DMFB/
│
├── Example/
│   ├── main.py
│   ├── render.py
│   ├── input_assay/
│   │   ├── assay_1.py
│   │   ├── ...
│   │   └── ...
│   │
│   └── rendered_output/output_frames
│
├── README.md
└── requirements.txt
```

---

# Problem Formulation

The goal of in-field testing is to route a test droplet over the DMFB grid such that:

- Assay execution is not interrupted
- Total footprint coverage is achieved
- Total routing time is minimized
- The test droplet finally reaches the sink

The routing process is performed concurrently with the running bioassay.

---

# Assay Input Representation

Each assay file (for example `assay_1.py`) represents a sample bioassay running on the DMFB grid.

The assay description mainly contains:

- Grid dimensions
- Dynamic obstacle locations
- Footprint information
- Source position

---

# 1. Grid Dimensions

Example:

```python
R = 11
C = 11
```

Where:

- `R` = number of rows
- `C` = number of columns

The DMFB is represented as a 2D grid.

Example coordinate system:

```text
(0,0) ----------------------> Columns
  |
  |
  |
  |
 Rows
```

Each grid cell corresponds to an electrode on the biochip.

---

# 2. Dynamic Obstacles

The `OBSTACLES` array represents assay droplet positions at different time stamps.

Example:

```python
OBSTACLES = [
    [],
    [(9, 1), (9, 9), (5, 1), (5, 9)],
    [(9, 2), (9, 8), (5, 2), (5, 8)],
    [(9, 3), (9, 7), (5, 3), (5, 7)],
]
```

Here:

- `OBSTACLES[t]` gives obstacle positions at time step `t`
- These obstacles correspond to assay droplets
- The test droplet cannot occupy these cells

Example:

At:

```python
t = 1
```

Obstacle positions are:

```python
[(9, 1), (9, 9), (5, 1), (5, 9)]
```

At:

```python
t = 2
```

Obstacle positions become:

```python
[(9, 2), (9, 8), (5, 2), (5, 8)]
```

This shows that assay droplets dynamically move over time.

---

# 3. Footprint Representation

The `FOOTPRINT` array stores movement traces of assay droplets.

Example:

```python
FOOTPRINT = [
    ((9, 1), (9, 2)),
    ((9, 2), (9, 3)),
    ((9, 3), (9, 4)),
    ((9, 4), (9, 5)),
]
```

A footprint:

```python
((9, 1), (9, 2))
```

means the assay droplet moved from:

```text
(9,1) -----> (9,2)
```

between two consecutive time steps.

These footprint locations must eventually be covered by the test droplet to ensure proper in-field testing.

---

# 4. Test Droplet Configuration

Example:

```python
START = (0, 0)
SINK = (9, 9)
```

Where:

- `START` = initial position of the test droplet
- `SINK` = final destination after testing completion

---

# Routing Objective

The RL agent learns to:

1. Avoid dynamic assay droplets
2. Cover maximum assay footprints
3. Reduce routing time
4. Preserve assay integrity

After assay completion time, a greedy strategy is used to:

- Cover all remaining uncovered footprints
- Route the droplet to sink efficiently

---

# Simulation Demo

<p align="center">
  <img src="Example/rendered_output/output_frames/agent_path.gif" width="300"/>
</p>

# Example Illustration

Example movement of an assay droplet:

```text
Time t = 1

(9,1) ●
```

```text
Time t = 2

(9,2) ●
```

Generated footprint:

```text
(9,1) ---------> (9,2)
```

The RL agent later attempts to cover these footprint edges while avoiding collisions with active assay droplets.

---

# Workflow

```text
Assay File
     ↓
Dynamic Obstacles + Footprints
     ↓
RL-Based Training
     ↓
Best Action Sequence
     ↓
Greedy Coverage of Remaining Footprints
     ↓
Sink Routing
     ↓
Visualization using render.py
```

---

# Dependencies

Install the following dependencies before running the project:

```bash
contourpy==1.3.3
cycler==0.12.1
fonttools==4.61.1
ImageIO==2.37.2
kiwisolver==1.4.9
matplotlib==3.10.8
numpy==2.4.2
packaging==26.0
pillow==12.1.1
pip==24.0
pyparsing==3.3.2
python-dateutil==2.9.0.post0
six==1.17.0
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

# How to Run

## Step 1: Go to Example Folder

```bash
cd Example
```

---

## Step 2: Configure Hyperparameters

Open `main.py` and modify the hyperparameters according to the experiment requirements.

Typical parameters include:

- Number of episodes
- Learning rate
- Discount factor
- Epsilon decay
- Reward values
- Grid dimensions

Also select the required assay configuration file.

---

## Step 3: Run Training

Execute:

```bash
python main.py
```

The RL agent will start training and learn routing paths for the test droplet.

After training:

- The best routing path is generated
- Action sequence arrays are obtained
- Footprint coverage statistics are produced

After assay execution completes, the greedy algorithm automatically:

- Covers remaining footprints
- Routes the droplet to sink

---

## Step 4: Generate Visualization

Copy the generated action sequence and paste it into `render.py`.

Then run:

```bash
python render.py
```

This generates a grid visualization showing:

- Assay droplets
- Test droplet movement
- Covered footprints
- Dynamic obstacle movement
- Final sink routing

---

# Output

The framework produces:

- Optimal droplet routing paths
- Action sequence arrays
- Grid-based visualization
- Footprint coverage statistics
- Sink routing after assay completion
- Reduced test completion time compared to SAT-based methods

---

# Research Contribution

This work proposes a scalable RL-based framework for concurrent in-field testing of DMFBs.

The proposed approach:

- Replaces computationally expensive SAT-based routing
- Handles dynamic obstacle movement efficiently
- Preserves ongoing bioassay execution
- Improves scalability for larger DMFB grids
- Reduces routing time significantly

The integration of reinforcement learning with a greedy post-processing strategy improves both scalability and routing efficiency.

---

# Citation

If you use this work in your research, please cite the corresponding paper.

```bibtex
@misc{rl_dmfb_repo,
  title        = {In-Field Testing of DMFB using Reinforcement Learning},
  author       = {Ritik K. Koshta},
  year         = {2026},
  howpublished = {\url{https://github.com/Ritikkoshta02/In-Field-Testing-of-DMFB-using-Reinforcement-Learning}},
  note         = {GitHub repository}
}
```

---

# Authors

- Ritik Kumar Koshta
- Indian Institute of Technology Guwahati

---

# License

This project is intended for research and academic purposes.