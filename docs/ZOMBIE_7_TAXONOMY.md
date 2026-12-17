# Why Legacy Software Defenses Fail Against 7 Zombie Classes (500+ Stress Trials)

Software firewalls, AI anomaly detectors, and OS-level agents cannot deterministically contain all seven modern zombie attack vectors. Project Shuzi resolves them via black-box hardware-enforced containment (`188 KB` fixed SRAM, `0` post-init heap) and `≤1ms` physical circuit isolation *(internal containment mechanics disclosed strictly upon verified T/T closing)*:

| # | Zombie Class | Why Legacy Software Stacks Fail | Project Shuzi Verified Containment Outcome |
| :--- | :--- | :--- | :--- |
| **1** | **Valid-Key / Insider Zombie** | Uses legitimate credentials & valid MACs; firewalls treat hostile floods as trusted traffic. | **Single-Node Quarantine** isolates compromised credential holders without dropping healthy peers. |
| **2** | **Polymorphic / Mutated Zombie** | Randomizes payload structure to evade signature matching and ML models. | **Deterministic Invariant Enforcement** rejects malformed mutations at line rate (`101/101` injected mutants detected). |
| **3** | **Slow / Sawtooth Zombie** | Advances state slowly below alert thresholds to silently poison system state over time. | **Deterministic Drift Quarantine** catches low-rate state manipulation and isolates the node before fleet contamination. |
| **4** | **Volumetric Bomb & CPU Amplification** | Exhausts heap/DRAM (`OOM`) or forces heavy crypto/CRC loops to stall CPUs. | **Zero Post-Init Heap (`188 KB` SRAM)** absorbs `244.8M vec/s` with `0` thermal throttling across a `1T`-vector soak. |
| **5** | **Swarm Zombie** | Simultaneous multi-node bursts either overwhelm NOCs or force blind drops of real SOS signals. | **Per-Node Deterministic Rate Containment** throttles burst floods (`999,992` excess suppressed) while preserving `100%` genuine SOS. |
| **6** | **Self-Replicating Worm** | Compromised host OS propagates laterally across internal buses before software kill-switches react. | **`≤1ms` Physical MUX Cutoff** severs copper lanes; `3-strike` failure triggers non-volatile permanent latch (`AUTH_LOCKED`). |
| **7** | **Reboot / Power-Cut Replay** | Power loss resets counters, enabling nonce/keystream reuse or rollback attacks upon reboot. | **Atomic Power-Cut Survival** (`1,080` crash scenarios, `3–4s` hold-up power, `0/1,000` replay/keystream reuse). |
