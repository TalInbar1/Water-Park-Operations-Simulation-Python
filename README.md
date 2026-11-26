[README.md](https://github.com/user-attachments/files/35450634/README.md)
# Water Park Operations Simulation
## Discrete-Event Simulation in Python

### Project Overview
This project models the daily operation of a water park to find bottlenecks and improve service levels. Visitors arrive in different group types (families, teenagers and individuals), move between rides and food stands, and wait in queues. The simulation measures how the park performs and where visitors lose the most time.

### What We Built
* **Event-driven simulation engine:** A discrete-event simulation written from scratch in Python, using a priority queue (`heapq`) of future events.
* **Stochastic modeling:** Arrival and service times fitted to statistical distributions based on the provided data (`Data.xlsx`), with distribution checks in SciPy.
* **Queue modeling:** Queues and visitor movement between attractions, including Markov-chain transitions.
* **Performance metrics:** Average waiting times, queue lengths and resource utilization per attraction.

### Tech Stack
* **Language:** Python
* **Libraries:** NumPy, Pandas, SciPy, Matplotlib
* **Environment:** Google Colab / Jupyter Notebook

### Files
* `Simulation_Model.ipynb`: the full simulation, analysis and charts
* `Data.xlsx`: input data used to fit the distributions

### How to Run
1. Open `Simulation_Model.ipynb` in Google Colab or Jupyter.
2. Keep `Data.xlsx` in the same folder as the notebook.
3. Run all cells.

*Course project ("Operational Simulation & Data Modeling", grade 97/100), built as part of a team.*
