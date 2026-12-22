# A Square Deal: packing squares into squares

Work on the Kaggle competition [Squares in Squares](https://www.kaggle.com/competitions/squares-in-squares): fit n unit squares into the smallest square, for n from 1 to 1,000. It starts from credited public packings, tries a bounded refinement on the CPU and checks the exact exported decimals. Lower scores are better.

## Result

Best official score **22.0551806325** (notebook version 234, 22 December 2026), the best public notebook on that day. The [notebook](https://www.kaggle.com/code/prvsiyan/a-square-deal-research-to-verified-packings) takes the shortest public packing of every size, credits its author, checks all 1,000 sizes and adds the ones our own search has shortened, such as 904 squares in a side of 30.550171. Exact certificates for some of them are in [unit-square-certificates](https://github.com/cubres/unit-square-certificates).

The programs in this repository are the first version of that work. With them the score reached 22.3479666062 on 24 October 2026. Most of that gain came from newer public packings, and our own refinement added 0.0000823. See [the ablation](results/contact-ablation.json). We do not claim the public constructions or global optimality.

## Method

A linear program moves the square centres while the angles stay fixed. It then tries a few other separating axes where contacts press hardest. A change is kept only if the official interval metric accepts it and the score improves.

## What is here

| Path | Contents |
|---|---|
| [run_experiment.py](run_experiment.py) | Runs the refinement for one size |
| [contact_experiment.py](contact_experiment.py), [apply_refresh.py](apply_refresh.py) | Contact-axis experiment and bundle loader |
| [results/](results) | Scores, ablation and failed attempts; newest: [sizes improved on 22 December 2026](results/2026-12-22-improved-sizes.md) |
| [provenance.json](provenance.json), [artifact-hashes.json](artifact-hashes.json) | Input and output hashes |

Working log: [docs/LOG.md](docs/LOG.md).

## How to run

Python 3.12:

```bash
python -m pip install -r requirements.txt
python run_experiment.py \
  --seeds data/refresh-20261024-fresh-seeds.json \
  --metric-file data/metric.py \
  --n 928 --rounds 3 --output result-n928.json
```

The two input files are not in the repository. Get the seeds from [version 2 of the frozen dataset](https://www.kaggle.com/datasets/prvsiyan/a-square-deal-frozen-public-inputs/versions/2) and the metric from version 17 of the [official metric notebook](https://www.kaggle.com/code/metric/squares-in-squares). The exact extraction steps are in [docs/LOG.md](docs/LOG.md).

## Credits and reuse

- Public seeds: [franciscouzo/square-packing](https://github.com/franciscouzo/square-packing/tree/1c1715399709bc955e9b402947ab8b52bbacdfc3), with its own credit for each construction.
- Earlier layouts: `avazaku/squarecraft-beyond-the-grid-22-7417-lb` V1 and `lightningv08/22-6034-cuda-sweep-credited-packing-seeds` V2.
- [Public notebook](https://www.kaggle.com/code/prvsiyan/a-square-deal-research-to-verified-packings).

Terms for text and third-party material are in [NOTICE.md](NOTICE.md).

## Licence

Our own programs are under the [MIT licence](LICENSE). Text and third-party material: see [NOTICE.md](NOTICE.md).
