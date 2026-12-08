# Creation of Hybrid Quantum Key Distribution using GHZ State Generators and B92

A team research project completed through **Frontier Technology Institute in summer 2026** and presented at the **Frontier Technology Institute High School Research Symposium on August 7, 2026**.

## About the project

Quantum key distribution (QKD) uses quantum states to help people share a secret key and check for possible eavesdropping. In our research, we explored a way to combine two QKD models into a functional hybrid model with the goal of improving security. Our research question was:

**To what extent is our hybrid QKD model able to prevent eavesdroppers from intercepting data?**

While previous approaches used a quantum coin flip to randomly choose between the two QKD types, our model generates a key from each and combines their matching bits. We also studied how simulated eavesdropping and noise affect the model.

This repository contains the Python code and experiments we developed during the project.

### B92 QKD:

Alice (sender) and Bob (receiver) want to exchange a secret key without anyone else knowing. In the B92 model, Alice randomly assigns a polarization of 0 degrees or 45 degrees to every qubit. After receiving the encoded key, Bob randomly chooses a basis to measure each qubit. Publicly, Alice and Bob exchange how they encoded/decoded the qubits. When the bases match, the bit is kept and added to the final key. When they do not, the bit is discarded. Afterwards, Alice and Bob exchange a few bits in each of their keys, if the majority of them are the same, then they know that their key is safe. If they do not match up, an eavesdropper likely measured the qubits while they were encoded, collapsing the superposition and ruining the results. In this case, Alice and Bob would attempt to communicate again with a new key.

### GHZ-based QKD:

A GHZ state is the entanglement of three or more qubits in a quantum state. This state has significant applications to QKD because multi-qubit QKD with GHZ states have high nonlocality, which makes detecting eavesdroppers much easier. In this form of QKD, There are three parties: Alice, Bob, and Charlie(creator and arbitrator of the GHZ states). Charlie distributes one of the entangled qubits to each member. Afterwards, everyone applies Hadamard-gates randomly to the key they received. Next, the three parties publicly compare what bits they added the H-gates to. This form of QKD only passes a bit successfully to the key 1 out of 8 times. There is a 50% chance for a party to choose the same choice as another. ½ \* ½ \* ½ = ⅛. Therefore, more iterations of the GHZ-based QKD are needed to create a key of equal size compared to the B92 protocol, which sends a bit to the key 1 out of 4 times.

## How our algorithm works

1. Generate a key using the B92 model.
2. Generate a second key using the GHZ model.
3. Extend the GHZ key until both keys have the same length.
4. Compare the bits at each position.
5. Keep matching bits and discard bits that differ.

For example:

| Key | Bits |
| --- | --- |
| B92 key | `10110` |
| GHZ key | `10011` |
| Combined key | `101` (first, second, and fourth bits match) |

In this example, positions 1, 2, and 4 match. The combined key can be shorter than either starting key.

Start with [Hybrid_QKD_Model.py](Hybrid_QKD_Model.py) to see this process in the code.

## Coding skills used

We used **Python and Cirq** to build and simulate quantum circuits. The code demonstrates:

- **Functions and imports:** connecting separate parts of the program.
- **Lists, loops, and conditions:** storing keys, comparing bits, and building the combined key.
- **Random choices:** selecting bits and measurement bases for the simulations.
- **Quantum circuits:** using Hadamard and controlled-NOT gates to create GHZ states and measure qubits.
- **Noise models:** exploring depolarizing noise and bit-flip noise.
- **Math and graphs:** using state vectors, density matrices, and fidelity calculations to study how noise affects the model.
- **GitHub Teamwork:** sharing and developing code through GitHub.

These describe the team's code as a whole. Each student's work should be identified in the contribution section below.

## Main files

| File | What it does |
| --- | --- |
| [Hybrid_QKD_Model.py](Hybrid_QKD_Model.py) | Runs the two key generators, compares their keys, and prints the combined key. Start here. |
| [noise_with_b92_qkd.py](noise_with_b92_qkd.py) | Generates the B92 key with simulated noise. Used by the hybrid model. |
| [QKD_with_GHZ.py](QKD_with_GHZ.py) | Builds GHZ circuits and generates a key with simulated noise. Used by the hybrid model. |
| [GHZ_QKD.py](GHZ_QKD.py) | Compares GHZ simulations with and without a modeled eavesdropper. |
| [fidelity.py](fidelity.py) | Contains the calculations and plotting code used to explore fidelity as noise changes. Fidelity measures how closely a quantum state matches a reference state. |

## Other experiments

| File | What it contains |
| --- | --- |
| [B92_qkd.py](B92_qkd.py) | A B92 key generator without the added noise channel used in the noisy version. |
| [noise_and_qkd_with_ghz.py](noise_and_qkd_with_ghz.py) | Additional GHZ simulations with noise and modeled eavesdropping. |
| [ghz_group_b92_qkd.py](ghz_group_b92_qkd.py) | An earlier B92 experiment that prints circuits and measurements. |
| [bitflip_noise.py](bitflip_noise.py),<br>[depolarization_noise.py](depolarization_noise.py) | Short examples of adding noise to an existing circuit. |
| [quantum_coinflip.py](quantum_coinflip.py) | An example of previous models. Rather than combining the protocols, the models randomly selected a model to use each time. The hybrid model imports this file but does not use its function. |

`QKD_with_GHZ.ipynb` is currently empty. Use the Python files to view the code. Some files also contain links to the original Colab notebooks; access depends on their sharing settings.

## What we found

Our paper reports promising eavesdropper-detection results under the conditions we modeled. However, the model was very sensitive to noise: fidelity fell sharply as noise increased.

We concluded that the model was not practical under the conditions we studied without further improvements in noise reduction. Our simulations do not prove that the model is secure against every possible attack.

The project helped us practice turning a research idea into code, connecting algorithms, testing simulations, and explaining the limits of our results.

## How to explore the code

1. Open `Hybrid_QKD_Model.py` to follow the key-combination steps.
2. Follow its imports into `noise_with_b92_qkd.py` and `QKD_with_GHZ.py` to see how each starting key is generated.
3. Open `GHZ_QKD.py` to see the separate eavesdropping demonstration.
4. Open `fidelity.py` to see the noise analysis and plotting approach.

The files use Cirq, Cirq Google, Cirq Web, NumPy, SciPy, SymPy, and Matplotlib. They run local simulations rather than connecting to quantum hardware.

Some files were exported from Colab, and some are short experiments that need an existing circuit or notebook setup. For example, `fidelity.py` includes a Colab installation command. These files preserve our development work and are not all standalone programs.

## Team contributions

| Team member | Work completed |
| --- | --- |
| Lukas Kazmierczak — [ORCID](https://orcid.org/0009-0004-7682-0854) | Wrote the code for all B92 QKD files<br>Wrote the code for the final Hybrid QKD protocol<br>61 out of 81 GitHub contributions<br>Wrote the code for the quantum coinflip<br>Significant troubleshooting for GHZ QKD files |
| Aamir Adenwalla – [ORCID](https://orcid.org/0009-0008-9509-7760) | Ran extensive testing on preliminary GHZ, B92, and hybrid protocols<br>Debugged and decluttered all the main protocol file<br>Converted outputs of all three protocols into readable outputs |
| Vikrant Bhattacharjee | Wrote the code for all GHZ QKD files<br>Wrote the code for all noise files<br>Wrote the code for all GHZ eavesdropper files<br>Assisted with other eavesdropper testing codes |
| Junwoo Kim | Wrote code for parts of both GHZ and B92 QKD files<br>Debugged both files and noise implementations<br>Helped organize group work and keep timelines<br>Wrote code for quantum coinflip |

## Supervision and support

Research was supervised by **Dr. Rodrigo Araiza Bravo** ([ORCID](https://orcid.org/0000-0002-5550-7576)), with instruction from **Kian Jansepar** and technical support from teaching assistant **Aaditya Bhattacharya**.

We thank them and **Frontier Technology Institute** for their guidance and support.

## Paper and presentation

### Working paper

Kazmierczak, L., Adenwalla, A., Bhattacharjee, V., & Kim, J. (2026). *Creation of hybrid quantum key distribution using GHZ state generators and B92* [Unpublished working paper]. Frontier Technology Institute.

[Read the paper (PDF)](https://drive.google.com/file/d/1KXEhbKR9iyUk3PEXO8ZVtecYkxy8EY1d/view)

### Symposium presentation

Kim, J., Kazmierczak, L., Bhattacharjee, V., & Adenwalla, A. (2026, August 7). *Creation of hybrid quantum key distribution using GHZ state generators and B92* [Symposium presentation]. Frontier Technology Institute High School Research Virtual Symposium.

[View the symposium presentation (PDF)](https://drive.google.com/file/d/11tpNUnndKtQKTk4bOWYXYLTNjrckMRzb/view)  
[Watch the symposium presentation (mp4)](https://drive.google.com/file/d/10WjUZJJ8cntNHcyiHSTgBbIXgUdVbpCj/view?usp=drive_link)

## Notes and References

Our project built on ideas from:

*Sykot, A., Rahman, M. H., Anannya, R. T., & Mahdy, M. R. C. (2025). Combining entanglement‐ and non‐entanglement‐based quantum key distribution protocol with GHZ state. Quantum Engineering, 2025(1).*

[Read the original paper](https://doi.org/10.1155/que2/6079632)  
[Other sources used in our research](https://docs.google.com/document/d/1IkcLx5vm5haZx2OQb5X3ATyNldrn_GAWqOOzztWwo-s/edit?tab=t.0)

## Documentation note

AI assisted with drafting this README, including summaries of the paper, presentation, and repository files. The team reviewed and edited the draft for accuracy before publishing it on GitHub. This assistance was for the documentation and does not describe how the research or code was created.
