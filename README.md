# Bio Inspired Systems Lab (23CS5BSBIS)

Lab programs and applications for the Bio Inspired Systems course (5th Semester, Sep 2026 - Jan 2027) at B.M.S. College of Engineering, Bengaluru.

- **Name:** Sharan S
- **USN:** 1BM24CS264
- **Department:** Computer Science and Engineering

## Repository Structure

The repository contains 14 folders: 7 core algorithm programs and 7 domain-specific applications. Each folder contains three files:

- `1BM24CS264_<Name>_Pseudocode.jpg` - handwritten pseudocode from the observation book
- `1BM24CS264_<Name>_Code.ipynb` - Python implementation as a Jupyter notebook with saved outputs
- `1BM24CS264_<Name>_Output.jpg` - recorded output from the observation book

## Programs

| # | Program | Objective | Folder |
|---|---|---|---|
| 1 | Genetic Algorithm | Maximize `f(x) = x^2` for a 5-bit integer | [01_Genetic_Algorithm](01_Genetic_Algorithm/) |
| 2 | Particle Swarm Optimization | Minimize `f(x) = x^2` in `[-10, 10]` | [02_Particle_Swarm_Optimization](02_Particle_Swarm_Optimization/) |
| 3 | Ant Colony Optimization | Solve the 5-city Travelling Salesman Problem | [03_Ant_Colony_Optimization](03_Ant_Colony_Optimization/) |
| 4 | Cuckoo Search | Minimize the 2D sphere function in `[-5, 5]` | [04_Cuckoo_Search](04_Cuckoo_Search/) |
| 5 | Grey Wolf Optimizer | Minimize the 2D sphere function in `[-10, 10]` | [05_Grey_Wolf_Optimizer](05_Grey_Wolf_Optimizer/) |
| 6 | Parallel Cellular Algorithm | Minimize `f(x, y) = x^2 + y^2` on a 5x5 grid | [06_Parallel_Cellular_Algorithm](06_Parallel_Cellular_Algorithm/) |
| 7 | Gene Expression Algorithm | Minimize `f(x) = x^2 - 4x + 4` using digit chromosomes | [07_Gene_Expression_Algorithm](07_Gene_Expression_Algorithm/) |

## Applications

| # | Application | Algorithm | Folder |
|---|---|---|---|
| 1 | Budget-Constrained Project Resource Allocation | Genetic Algorithm | [08_Resource_Allocation_GA](08_Resource_Allocation_GA/) |
| 2 | Neural Network Hyperparameter Tuning (Digits Dataset) | Particle Swarm Optimization | [09_Neural_Network_Tuning_PSO](09_Neural_Network_Tuning_PSO/) |
| 3 | Capacitated Vehicle Routing Problem | Ant Colony Optimization | [10_Vehicle_Routing_ACO](10_Vehicle_Routing_ACO/) |
| 4 | Solar PV Maximum Power Point Tracking | Cuckoo Search | [11_Solar_PV_MPP_CS](11_Solar_PV_MPP_CS/) |
| 5 | Multi-Phase Traffic Signal Timing | Grey Wolf Optimizer | [12_Traffic_Signal_Timing_GWO](12_Traffic_Signal_Timing_GWO/) |
| 6 | Smart Traffic Management Across Intersections | Parallel Cellular Algorithm | [13_Smart_Traffic_Management_PCA](13_Smart_Traffic_Management_PCA/) |
| 7 | University Examination Timetable Scheduling | Gene Expression Algorithm | [14_Exam_Timetable_GEA](14_Exam_Timetable_GEA/) |

## Setup and Usage

### Prerequisites

- Python 3.8 or higher
- `numpy`
- `scikit-learn` (required for `09_Neural_Network_Tuning_PSO`)
- `jupyter` (to run `.ipynb` files locally)

### Running Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/sharancode3/BIS-LAB.git
   cd BIS-LAB
   ```

2. Install dependencies:

   ```bash
   pip install numpy scikit-learn jupyter
   ```

3. Open any notebook in Jupyter, VS Code, or Google Colab:

   ```bash
   jupyter notebook
   ```

## Notes

- Programs 1, 2, 3, and Application 5 prompt for parameters at runtime via `input()`.
- Fixed random seeds are set in the notebooks for reproducibility, though minor output variations may occur across different Python or NumPy versions compared to the scanned observation book outputs.
