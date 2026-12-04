# Encrypted Traffic Fingerprinting — Browser, OS and App Detection

Final project, B.Sc. Computer Science, Ariel University (2022). Team of two: Maxim Raykher and Omri Yonatani.

## The problem

HTTPS hides *what* a user sends, but not *how* the traffic looks: packet sizes, timing and the TCP/TLS handshake still
leak information. The question: from encrypted traffic alone, how accurately can a model tell which **operating system,
browser and application** produced it — and which part of the traffic gives it away?

This matters on both sides of security: network teams use it for visibility and policy enforcement on encrypted
traffic; attackers use the same fingerprinting for reconnaissance before an attack.

## What we did

Starting from the published BOA study (Muehlstein et al., *Analyzing HTTPS encrypted traffic to identify user's
operating system, browser and application*), we ran four experiments on the BOA dataset:

1. **Deep-learning models** — reproduced three published classifiers (M1CNN, M2CNN, Distiller) on the BOA dataset.
2. **Handshake ablation** — re-ran the models after stripping the TCP and TLS handshakes from every capture.
3. **One model vs. three** — compared a single classifier for the full ⟨OS, browser, app⟩ tuple against separate
   classifiers per label.
4. **Graph approach** — tested MAppGraph (graph neural network) as an alternative representation.

```
PCAP captures ──► NFStream flow extraction + custom features ──► CSV ──► models (5-fold CV, 80/20 split)
                  • first 784 payload bytes                              • M1CNN (1-D CNN)
                  • 32×4 header matrix (direction, size, Δt, TCP window) • M2CNN (2-D CNN)
                  • 5×14 statistical "image"                             • Distiller (multimodal)
                                                                         • RF / SVM / KNN
```

## Results

| Model | Accuracy | Accuracy without TCP/TLS handshake |
|---|---|---|
| M1CNN | 94.1% | 60.9% |
| M2CNN | 96.1% | 60.7% |
| **Distiller** | **98.3%** | 82.5% |
| BOA paper baseline (RF / SVM) | 96.1% | — |

Separate classifiers: OS 100% (Random Forest), browser 96.6% (Random Forest), application 92% (SVM-RBF); a single
classifier for the full tuple reached 90%. MAppGraph reached 93.2% on a partial dataset.

**Key finding:** removing the handshake cut accuracy by 16–35 points. Most of the identifying signal lives in the
handshake (OS fingerprint, TLS parameters), not in the encrypted payload — useful both for building classifiers and for
designing defences against fingerprinting.

Full write-up: [report (PDF)](Reports/BOA_Report.pdf) · [presentation (PDF)](Reports/BOA_Presentation.pdf).

> Note on precision/recall: in the original 2022 scripts the two values were stored in swapped fields, so the precision and recall figures in the report may be swapped. Accuracy (the figure quoted above) was unaffected. The scripts in this repository are corrected.

## Repository layout

| Folder | Contents |
|---|---|
| `Models_1CNN_2CNN_Distiller/` | Feature extraction (NFStream plugins) and the three deep-learning models |
| `BOA_Models/` | Classic-ML pipeline (RF, SVM, KNN) — adapted from the BOA authors' open-source code, see Credits |
| `mappgraph/` | MAppGraph graph-neural-network notebooks |
| `Reports/` | Project report and presentation (PDF) |

## Running it

Developed with Python 3.8. Dependencies are listed in `requirements.txt`.

```bash
pip install -r requirements.txt
# 1. Extract features from a folder of .pcap files (set input_path / out_path in main.py)
python "Models_1CNN_2CNN_Distiller/Feature Extraction/main.py"
# 2. Train and evaluate a model on the resulting CSV (edit the CSV path in the script)
python Models_1CNN_2CNN_Distiller/M1CNN/main.py
```

The BOA dataset is not included (size and licensing); it is available from the original paper's authors.

## Credits

- Dataset and classic-ML pipeline: J. Muehlstein et al. — [paper](https://arxiv.org/abs/1603.04865); `BOA_Models/` is
  adapted from their open-source code (MIT licence).
- Model architectures: [M1CNN](https://www.researchgate.net/publication/319054632),
  [M2CNN](https://ieeexplore.ieee.org/document/7899588),
  [Distiller](https://www.researchgate.net/publication/348355205),
  [MAppGraph](https://www.researchgate.net/publication/354687255).

---

This is a cleaned public copy of the original project repository: generated files and personal data removed, metric labels fixed. Original authors: Maxim Raykher and Omri Yonatani.
