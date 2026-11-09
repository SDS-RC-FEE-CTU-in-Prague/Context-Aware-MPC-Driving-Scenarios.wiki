Support Vector Machine Parameters:

RBF-kernel SVM on the feature vector over the last $t_w$ seconds:

$$\eta = [\bar v,\ \sigma_v,\ \text{stop share},\ \overline{a^+},\ \sigma_a,\ I_{rms},\ \bar P]$$

| Parameter | Symbol | Value | Unit | Meaning |
|---|---|---|---|---|
| `WINDOW_S` | $t_w$ | 10 | s | Feature window |
| `SVM_C` | $C$ | 1024 ($2^{10}$) | – | Soft-margin penalty |
| `SVM_GAMMA` | $\gamma$ | 0.0032 | – | RBF kernel width |
| `GRID_SEARCH` | – | False | – | If True: $C \in 2^{-5..15}$, $\gamma \in 2^{-15..3}$, 5-fold group CV |
| `N_TRAIN` | – | 8000 | windows | Training windows (sampled every 5 s) |
| `CLASS_WEIGHTS` | $w_j$ | Eco 2.0 · Normal 6.5 · Aggressive 10.0 | – | Class weights (penalty $C\,w_j\,\xi_i$) |

Hidden Markov Model Parameters:

Forecast over the MPC horizon: $\pi_{k+m|k} = \pi_{k|k}\,\Psi^{m\,\Delta t}$

### Emission matrix Λ (`EMISSION`)

$\Lambda_{ij} = P(\text{SVM says } j \mid \text{true context } i)$ — set in `config.py` (overrides the identified matrix).

| true \ SVM label | Eco | Normal | Aggressive |
|---|---|---|---|
| **Eco** | 0.80 | 0.19 | 0.01 |
| **Normal** | 0.15 | 0.72 | 0.13 |
| **Aggressive** | 0.13 | 0.12 | 0.75 |

### Transition matrix Ψ (`TRANSITION`, Δt = 1 s)

$\Psi_{ij} = P(\text{context } j \text{ at } k+1 \mid \text{context } i \text{ at } k)$ — set in `config.py` (overrides the identified matrix).

| context at k \ k+1 | Eco | Normal | Aggressive |
|---|---|---|---|
| **Eco** | 0.87 | 0.12 | 0.01 |
| **Normal** | 0.08 | 0.85 | 0.07 |
| **Aggressive** | 0.03 | 0.10 | 0.87 |

Rows are normalised to sum to 1 before use.


Controllers: 


### Fixed weights (`MPC_FIXED`, plain MPCs)

| $q_T$ | $q_{low}$ | $w_E$ [1/Wh] | $q_{sw}$ |
|---|---|---|---|
| 10.0 | 10.0 | 0.8 | 2.0 |

### Mode weights (`MODE_SETTINGS`, mode-switching MPC)

| Context | $T_{ref}$ [°C] | $q_T$ | $q_{low}$ | band $b$ [K] | $w_E$ [1/Wh] | $q_{sw}$ | $q_{term}$ |
|---|---|---|---|---|---|---|---|
| **Eco** | 25.0 | 7.0 | 100.0 | 0.5 | 20.0 | 10.0 | 2.0 |
| **Normal** | 25.0 | 10.0 | 50.0 | 1.0 | 8.0 | 5.0 | 3.0 |
| **Aggressive** | 45.0 | 100.0 | 5.0 | 3.0 | 1.0 | 0.1 | 5.0 |

When pre-cooling is triggered, the Aggressive weights and $T_{pre}$ = 24 °C are used over the whole horizon.

### On/off reference controller

| Parameter | Value | Meaning |
|---|---|---|
| `ONOFF_T_ON` | 25.0 °C | Compressor on when $T_s \ge$ this |
| `ONOFF_T_OFF` | 23.0 °C | Compressor off when $T_s \le$ this |
| `ONOFF_OP` | OP5 | Operating point while on |