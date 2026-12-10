# Historical detector comparison

This note preserves results from an earlier detector experiment. The weights and evaluation files referenced by the original handoff are not included in this checkout. Treat these figures as historical evidence, not as a benchmark of the current app or the installed checkpoints.

The two experimental detectors were scored on the same 22 historically labelled images:

| Model | Precision | Recall | F1 | mAP50 | mAP50–95 | Centres matched |
|---|---:|---:|---:|---:|---:|---:|
| V2 | 11.1% | 9.1% | 10.0% | 2.6% | 0.9% | 7/22 |
| V4 | 35.7% | 31.8% | 33.7% | 17.5% | 3.7% | 16/22 |

Centre matches used a 22-pixel tolerance at detection confidence 0.15. In a separate historical umpiring replay, both models made 3 correct calls in 11 labelled binary deliveries and deferred eight. V2 called one of two NO-BALLs; V4 called neither. Neither issued a wrong-side call. Accuracy on unseen recordings was not established.
