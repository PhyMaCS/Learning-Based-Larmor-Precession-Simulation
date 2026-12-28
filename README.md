# Larmor Precession & Hybrid QNN Simulation

First-year physics exploration of two-qubit entanglement-assisted interference and a hybrid `SamplerQNN` probability fitter in Qiskit/PyTorch.

## Design & Scope
- **Workflow:** Physics framing, circuit structure, and viva notes were worked out on paper first; AI was used as a tutor and for syntax/debugging support.
- **Scope:** Pedagogical simulation of joint two-qubit measurement fringes and surrogate fitting; not a calibrated spectrometer or fault-tolerant hardware benchmark.

## Physics & Model Summary
- **Larmor scale:** Uses the gyromagnetic relation $\gamma = \frac{qg}{2m}$ and Larmor frequency scale $\omega = \gamma B_0$ (noting sign conventions separately when comparing against lab frames).
- **Why 2 qubits:** Moves from a 2D single-qubit state to a 4D joint Hilbert space (`00`, `01`, `10`, `11`) via `H` + `CX`, allowing a local `RGate` + `HGate` on qubit 1 to modulate interference across all four outcome probabilities.
- **Hybrid QNN:** Generates target probability distributions over swept angles using `StatevectorSampler` shots and fits them with a `TorchConnector(SamplerQNN)` model.

![2x2 probability fit](download.png)
*Exact physics (`StatevectorSampler`, 1000 shots/point, 0°–360° in 5° steps) vs. hybrid `SamplerQNN` fit after 300 Adam epochs; treat parameter scales as qualitative until units are unified.*

## Limitations & Caveats
- Parameter conventions in the prototype mix angular/sweep scaling—verify units and shot-noise variance (`~1/sqrt(N)`) before claiming quantitative agreement.
- Hardware noise on real two-qubit devices generally exceeds a simple 2x multiplier single-qubit error due to two-qubit gate infidelities, crosstalk, and readout error.

## Future Work
- Train an inverse model to infer the applied magnetic field $B$ directly from measured probability curves/waveforms.
- Add convergence checks across shot counts and compare against noiseless analytical expectations.
