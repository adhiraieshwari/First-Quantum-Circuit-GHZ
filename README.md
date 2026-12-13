# First Quantum Circuit – GHZ State Simulation

## Project Overview
This project demonstrates the creation and simulation of a 3-qubit GHZ (Greenberger–Horne–Zeilinger) state using Qiskit.

The quantum circuit is executed using the Qiskit Aer simulator, and the measurement results are visualized using a histogram.

## Objective
To understand the basic concepts of quantum computing by building a 3-qubit entangled state and observing its measurement outcomes.

## Technologies Used
- Python
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## Quantum Circuit
The circuit uses:
- 3 Qubits
- 3 Classical Bits
- Hadamard (H) gate
- CNOT (CX) gates
- Measurement operations

## Implementation Steps
1. Installed the required Python libraries.
2. Created a 3-qubit quantum circuit.
3. Applied a Hadamard gate to the first qubit.
4. Applied two CNOT gates to create entanglement.
5. Measured all three qubits.
6. Simulated the circuit using Qiskit Aer.
7. Retrieved and visualized the measurement results.

## Expected GHZ State

(|000⟩ + |111⟩) / √2

## Simulation Results

The circuit was simulated with 1024 shots.

Example measurement results:

| Measurement | Count | Percentage |
|---|---:|---:|
| 000 | 549 | 53.61% |
| 111 | 475 | 46.39% |

The results show that the circuit produces only the measurement outcomes 000 and 111, approximately equally distributed.

*Note: Measurement counts may vary between simulation runs.*

## Project Files
- `First_Quantum_Circuit_GHZ_Final.ipynb` – Jupyter Notebook containing the implementation and simulation.

## How to Run
1. Open the notebook using Google Colab.
2. Run the cells in sequence.
3. Observe the quantum circuit and simulation results.

## Learning Outcomes
- Understood the basics of qubits and classical bits.
- Learned how to apply Hadamard and CNOT gates.
- Explored quantum entanglement.
- Built and simulated a GHZ state using Qiskit.
- Visualized quantum measurement results.

## Screenshots

### 1. Quantum Circuit
<img width="1788" height="258" alt="image" src="https://github.com/user-attachments/assets/b6183ceb-ed75-4e45-a4e0-667e6ff51361" />


### 2. Measurement Counts
<img width="1750" height="253" alt="image" src="https://github.com/user-attachments/assets/c4172770-b0d3-41c8-8821-80affc9b84e5" />


### 3. Simulation Histogram
<img width="1792" height="664" alt="image" src="https://github.com/user-attachments/assets/97b791d4-c223-4172-9b81-03c81f925258" />


### 4. Measurement Percentages
<img width="1788" height="258" alt="image" src="https://github.com/user-attachments/assets/ecf0f7cc-3949-483c-9750-891ce1e99000" />


## Conclusion
This project provided hands-on experience with basic quantum circuit construction, entanglement, simulation, and measurement using Qiskit.

**Note:** This project was executed using a quantum simulator, not actual quantum hardware.
