# Zero-Knowledge Proofs and Oblivious Transfer in Federated Learning

Arrhythmia classification (MIT-BIH, AAMI classes N, S, V, F, Q), extending Assignment 2.
Patient-separated train/test split, 5 clients with a non-IID Dirichlet split (alpha 0.3), 20 rounds,
1 local epoch, 36-8-5 MLP (341 parameters, kept small so that every parameter can be proven).

## Reproduce
    pip install -r requirements.txt
    python fl.py        # 18 runs; resumes from results/*.json. Delete them to retrain (about 45 min)
    python tests.py     # ZKP and OT security tests
    python report.py    # metrics table and figures
MIT-BIH is downloaded from PhysioNet on first use (set MITDB_DIR to use a local copy).

## Protocol design
Each round:
1. Clients train locally; update u = local weights - global weights, clipped to L2 norm 3.0.
2. **Commit and prove** (`zkp.py`): the update is quantized (9 fractional bits) and each coordinate is
   committed with a Pedersen commitment on secp256k1. A non-interactive (Fiat-Shamir) proof shows
   (a) each coordinate fits in 12 bits, (b) each S_j commits to x_j squared, (c) B^2 minus the sum of
   squares is non-negative. The proof is bound to the experiment, seed, round and client.
3. The server rejects invalid proofs and publishes the accepted set.
4. **Secure aggregation** (`fl.py`): accepted clients send n_i*x_i and n_i*r_i hidden by pairwise masks.
   Masks cancel in the sum. The server checks that the sums open the product of the commitments
   raised to n_i, so a client cannot prove one update and send another.
5. **OT** (`ot.py`, Chou-Orlandi 1-out-of-5): each client picks the class among S, V, F with the lowest
   local validation recall, retrieves that class prototype (feature mean and std) without revealing
   which, and adds 200 synthetic beats drawn from it to its local training.

## Security assumptions
- Server and clients follow the protocol in OT (semi-honest). Clients may send bad updates or proofs.
- Discrete log / CDH are hard on secp256k1; SHA-256 and SHAKE-256 behave as random oracles.
- Sample counts n_i are public and **trusted**. A client lying about n_i is not detected.
- At least two clients are accepted, and clients do not collude with the server to unmask others.

## Metrics (final round, mean ± std over 3 seeds)
In attacked runs, client 0 sends its update multiplied by -20. Times are per client, except
aggregate_s, which is per round. Proof sizes are estimated from the serialized element counts.

| Metric | Plain FedAvg | FedAvg+ZKP | FedAvg+ZKP+OT | Plain FedAvg (attacked) | FedAvg+ZKP (attacked) | FedAvg+ZKP+OT (attacked) |
|---|---|---|---|---|---|---|
| accuracy | 0.885 ± 0.011 | 0.886 ± 0.009 | 0.898 ± 0.011 | 0.311 ± 0.483 | 0.812 ± 0.127 | 0.818 ± 0.146 |
| precision_macro | 0.299 ± 0.079 | 0.301 ± 0.077 | 0.390 ± 0.051 | 0.085 ± 0.136 | 0.293 ± 0.084 | 0.359 ± 0.079 |
| recall_macro | 0.335 ± 0.061 | 0.336 ± 0.057 | 0.391 ± 0.023 | 0.256 ± 0.097 | 0.358 ± 0.089 | 0.408 ± 0.009 |
| f1_macro | 0.306 ± 0.066 | 0.308 ± 0.064 | 0.356 ± 0.040 | 0.097 ± 0.147 | 0.291 ± 0.071 | 0.339 ± 0.064 |
| precision_weighted | 0.880 ± 0.032 | 0.881 ± 0.031 | 0.913 ± 0.009 | 0.293 ± 0.504 | 0.882 ± 0.040 | 0.913 ± 0.014 |
| recall_weighted | 0.885 ± 0.011 | 0.886 ± 0.009 | 0.898 ± 0.011 | 0.311 ± 0.483 | 0.812 ± 0.127 | 0.818 ± 0.146 |
| f1_weighted | 0.881 ± 0.022 | 0.881 ± 0.020 | 0.898 ± 0.012 | 0.291 ± 0.496 | 0.833 ± 0.082 | 0.847 ± 0.101 |
| prove_s | 0.00 | 0.86 | 0.87 | 0.00 | 0.87 | 0.86 |
| verify_s | 0.00 | 0.87 | 0.89 | 0.00 | 0.76 | 0.75 |
| proof_KB | 0 | 717 | 717 | 0 | 729 | 732 |
| ot_ms | 0.00 | 0.00 | 0.56 | 0.00 | 0.00 | 0.55 |
| ot_bytes | 0 | 0 | 1666 | 0 | 0 | 1666 |
| aggregate_s | 0.00 | 0.05 | 0.05 | 0.00 | 0.04 | 0.04 |
| malicious_rejected | - | - | - | 0/60 | 60/60 | 60/60 |
| honest_rejected | 0/300 | 0/300 | 0/300 | 0/240 | 0/240 | 0/240 |

## Security tests
| Test | Expected | Accepted / trials |
|---|---|---|
| valid update | accept | 10 / 10 |
| out-of-bound norm | reject | 0 / 10 |
| out-of-range coordinate (wraparound) | reject | 0 / 10 |
| tampered response | reject | 0 / 10 |
| swapped commitment | reject | 0 / 10 |
| replayed proof (other round) | reject | 0 / 10 |
| honest masked update | accept | 10 / 10 |
| sent value differs from proven value | reject | 0 / 10 |
| OT: chosen item recovered | accept | 200 / 200 |
| OT: unchosen item opened | reject | 0 / 800 |
| OT: sender view consistent with any choice | accept | 1000 / 1000 |

The last OT row uses the sender secret, in the test only, to show that the message the sender receives
is consistent with all five choices. This is the reason the sender learns nothing about the choice.

## Figures
![curves](results/curves.png)
![overhead](results/overhead.png)
![confusion](results/confusion.png)

## Findings
- **ZKP does not change clean accuracy** (0.886 vs 0.885). It is a validity check.
- **The attack can destroy plain FedAvg** (mean macro F1 0.097). ZKP rejected the attacker in 60/60 rounds.
- **The effect depends on the attacker's data share**: 82%, 4% and 16% for seeds 0, 1 and 2. With 4%,
  weighted averaging already limits the damage. With 82%, plain FedAvg collapses, and rejecting the
  client also loses most of the training data, so accuracy stays lower than in the clean run.
- **ZKP+OT had higher mean macro F1** (0.356 vs 0.308). The gain comes from the prototype augmentation,
  not from OT itself, which only hides the choice. It is within the spread of 3 seeds and was not
  consistent across them, so it is not conclusive.
- **Cost:** proving and verifying take about 0.9 s each and about 717 KB per client per round.
  OT takes under 1 ms and about 1.7 KB.

## Limitations
- A norm bound does not stop in-bound poisoning (for example, label flipping with a small update).
- Class prototypes and class counts are computed directly from pooled training data in this
  simulation. A real deployment must compute them with secure aggregation, and they reveal
  population-level statistics.
- All parties run in one process. There is no networking, authentication or dropout handling.
- Rare classes (F, Q) are detected very poorly. The small model scores lower than a CNN would.
- This is educational code and has not been audited. Do not use it to protect real patient data.
