# cnn-vit-robustness-protocols

Code, evaluation records, pre-registration documents and verification scripts for

> C. Sahin and O. Yildirim, "Less a Weak Source than a Different One: Vulnerability, Similarity and Direction in CNN-ViT Adversarial Transfer under an Architecture-by-Initialization Design", submitted to IEEE Access, 2026.

## Summary

Adversarially trained vision transformers (ViTs) look like weak transfer
sources against CNNs, but
two models cannot split this asymmetry between source and target. The paper
factors transfer rates into target vulnerability, symmetric similarity and
directional residual, averaged over seven robust ResNet-family CNNs (the
panel), and tests registered predictions with two or three runs per cell
(brackets: 90% intervals over runs, given images and panel). Unless noted,
results concern target-correct log rates, this panel and CIFAR-10 at
eps = 8/255.

Of ViT-Tiny's source gap to ResNet-18, 0.936 [0.925, 0.948] is symmetric, and
the ViT's directional term (+0.012) is equivalent to zero within +/-0.10. In an
architecture-by-initialization design, the scratch-trained ViT is less similar
to the panel than the ResNet (-0.364 [-0.415, -0.314]), but it is also less
accurate and more vulnerable. Across the 224-pixel models, the residual
ViT-ResNet difference after a common vulnerability fit is -0.021. By the
registered rule, the dissimilarity is largely explained by robustness level.
ImageNet-1k initialization raises the ViT's similarity more (+0.260);
larger pre-training did not extend this. Averaged over initialization,
architecture leaves
the directional term within +/-0.10 (+0.003). Under each source's best attack,
0.960 of the gap remains.

On CIFAR-100 (own panel), the symmetric share (0.840) replicates, but
directional equivalence is refuted (+0.143). The directional term exceeds the
margin under both-correct conditioning and at eps = 16/255 (exploratory), and
is strongly negative in logits. On an ImageNetV2 panel (eps = 4/255),
transformers in two same-recipe pairs are descriptively less similar to CNNs
(-0.142), and on three datasets input-gradient cosine tracks similarity
(Spearman 0.893 to 0.944 net of model effects).

All numbers are taken from `results/C1_REFERANS_FOYU.md`, which
`scripts/build_reference_sheet.py` generates from the records.

## Pre-registration

| Path | Content |
|---|---|
| `raporlar/konsey_2026-10-29/ON_KAYIT_2026-10-29.md` | Main registration (panel tests, two-by-two design, attack side, masking), frozen on 29 October 2026 before any of the new runs |
| `raporlar/konsey_2026-10-29/ON_KAYIT_EK_B8_B10_2026-10-30.md` | First addendum (CIFAR-100, ImageNetV2, gradient alignment), frozen on 30 October 2026 before any of its matrices was computed |
| `raporlar/konsey_2026-10-29/ON_KAYIT_EK_CURUTME_2026-11-08.md` | Second addendum (blocks A, B, C1, C2, D, G, B1-09, B1-18), frozen on 8 November 2026 (commit a65507f) before any of its full runs. Its section 1 lists what had already been seen, including trial values for blocks A and G; its section 16 lists the digests of 21 files, all of which are in this repository |
| `raporlar/konsey_2026-10-29/DONDURMA_2026-11-08.txt` | Freeze record of the second addendum (digest and commit) |
| `raporlar/konsey_2026-10-29/ON_KAYIT_SAPMALAR_CURUTME_2026-11-08.md` | Deviation record of the second addendum (S1 to S3, and the repeat of block B on a second machine) |
| `results/q1_research/ONKAYIT_SAPMALAR.md` | Deviation log of the main registration and the first addendum, including the pre-run digests of the addendum scripts and the entry of 3 December 2026 written before the repeat of block B |
| `raporlar/curutme_2026-11-08/01_karar_tablosu.md`, `.json` | Verdict table of the second addendum: every estimate with its interval, source file, key path and verdict under the registered rule. The manuscript line numbers it quotes refer to an earlier draft |
| `raporlar/konsey_2026-10-29/hucre_tablosu*.json` | Cell tables (which checkpoint fills which design cell) whose digests the analysis outputs record |
| `experiments/q1_konsey_ayrisim.py` | The frozen analysis script |
| `experiments/q1_ek_ayrisim.py`, `experiments/q1_ek_gradyan_kosinus.py`, `experiments/q1_ek_transfer_matrix.py` | Scripts of the first addendum, digests recorded before their first run |
| `experiments/q1_curutme_transfer_matrix.py`, `experiments/q1_curutme_cka.py`, `experiments/q1_curutme_cozumleme.py`, `scripts/curutme_*.py`, `scripts/curutme_zincir.sh` | Scripts of the second addendum, frozen with it |
| `experiments/q1_curutme_bagimsiz_hesap.py`, `experiments/q1_curutme_kesif_ek.py` | Independent recomputation of the second addendum's estimates, and its exploratory readings; both written after the results |
| `experiments/q1_ek_masa.py`, `arsiv/b2_yardimci/_curutme_*.py`, `experiments/q1_kesif_uc_terimli_ayrisim.py` | Exploratory and sensitivity analyses computed after the results of the first two stages |
| `arsiv/b2_yardimci/_m12_ek_masa.py`, `arsiv/b2_yardimci/_m13_*.py` | Scripts that collected the post-hoc summary, the training recipe, the registry of rules and the timeline read by the reference sheet |
| `REGISTRATION_SHA256SUMS.txt` | Full-file digests at release time |

The registration documents are written in Turkish. In the development
repository they were committed at freezing (main registration: commit
e32f2ce, 29 October 2026; first addendum: commit 7325419, 30 October 2026;
second addendum: commit a65507f, 8 November 2026).

## Results of the second addendum

The verdicts follow the rules written in the addendum. Brackets are 90%
bootstrap intervals over test images, which do not carry variation between
training runs, unless stated otherwise. Against a panel of three XCiT
transformers (A), the directional term of the ImageNet-initialized ViT is
equivalent to zero (+0.026 [-0.004, 0.056]), but its similarity contrast to the
ResNet is negative (-0.034 [-0.048, -0.019]), so the expected mirror symmetry
did not hold. The block that was meant to separate architecture from accuracy
(B) gives no verdict: both matching conditions failed, and the adversarial
stage of its two runs was cut by the time limit, one of them after its second
epoch. Its estimate (-0.323 [-0.337, -0.308]) is descriptive only. A repeat on a
second machine on 3 December 2026 stopped at the clean stage, where validation
accuracies of 83.05% and 81.55% stayed below the 88.00% threshold, and it
produced no estimate. Larger pre-training had no effect of the registered size
on the ViT (C1: +0.014 in similarity, -0.011 in the directional term), and the
reading that the initialization effect is specific to the ViT was not supported
at that scale (C2: interaction -0.024 [-0.039, -0.007]). No new model was
flagged for gradient masking (D: largest PGD-10 minus AutoAttack difference 6.60
points, threshold 10). After a common fit on vulnerability (G), the ViT-ResNet
difference in similarity is -0.021 [-0.035, -0.011], inside the region
registered against the hypothesis; the dissimilarity is therefore read as
largely explained by robustness level, although the interval excludes zero and
vulnerability and family overlap in this set of models. The two-by-two contrasts
stayed in their registered regions at eps = 4/255 and 16/255, under PGD-50 (B1-09)
and at the last checkpoint (B1-18). In an exploratory reading outside the rules,
the directional term of the scratch-trained ViT rises to +0.150 [0.146, 0.154]
(interval over three runs) at eps = 16/255, beyond the +/-0.10 margin. Blocks A, B,
C1, D and G and the interaction of C2 carry a recorded deviation; the verdict
table states its effect on each verdict.

The residual difference of block G is stored in
`results/q1/curutme_2026-11-08/cozumleme_G.json` under
`sonuc.tum_modeller.blok_sonucu.artik_fark_V_eksi_R`. The point estimate can be
recomputed from the same file: fit `sigma` on `omega` over the 15 models listed
under `sonuc.tum_modeller.hucreler.<cell>.model` for the cells V-scr, V-scr+,
V-IN, V-IN21k, R224-scr, R224-IN and R224-SWSL, and subtract the mean residual
of the R cells from that of the V cells. Its interval needs the per-sample
records.

## Layout

| Path | Content |
|---|---|
| `results/c1_*` | CIFAR-10 campaign: per-sample clean/robust flags for every test image, model and seed; transfer, gradient, attention and depth-profile records; aggregated summaries |
| `results/q1/konsey_*` | Council round (main registration and first addendum): panel decomposition (`konsey_ayrisim_b2.json`), two-by-two design (`b4`), attack side (`b5`), masking (`konsey_b6_maskeleme.json`), CIFAR-100 (`konsey_b9_c100/`), ImageNetV2 (`konsey_b8_imagenetv2/`), gradient alignment (`konsey_b10_gradyan/`), post-hoc analyses (`konsey_ek_masa/`). The per-sample records are in `konsey_b2_panel/`, `konsey_b4_matris/`, `konsey_b5_saldiri/`, `konsey_b6_aa/` and the `matris/` subdirectories |
| `results/q1/curutme_2026-11-08/` | Second addendum: analysis outputs per block (`cozumleme_*.json`, `B109_*`, `B118_*`, `D_*`, `G/`), transfer matrices in aggregated form, chain status, the repeat on the second machine (`ofis_B/`) and the test runs made before freezing (`_duman/`, not results) |
| `results/q1/curutme_2026-11-07/` | Exploratory protocol, scale and inference analyses of 7 November 2026, and the later three-term split (`uc_terimli_ayrisim.json`) |
| `results/q1/` (other) | CIFAR-100 and SVHN replications of the protocol comparison, the L2 check, the checkpoint-selection ablation, pool fits and the machine-read Mahmood et al. (2021) tables |
| `results/C1_REFERANS_FOYU.md` | Generated reference sheet. Every number in the paper is taken from this file. Sections M14 to M17 hold the second addendum, the exploratory analyses, the repeat of block B and the three-term split |
| `logs/` | The chain log of the council round, and the logs cited in the deviation record of the second addendum that are small and free of machine paths |
| `src/analysis/protokoller.py` | The single definition of the four conditioning protocols |
| `scripts/build_reference_sheet.py` | Regenerates the reference sheet from the records |
| `experiments/` | Evaluation and analysis drivers (matrix computation needs the checkpoints) |
| `src/`, `cli/`, `configs/` | Training, attack and evaluation code |
| `paper/figures_v3/` | Data (`veri/`), provenance files (`*.kanit.json`) and scripts of the current figures |
| `data/val_split_indices*.json` | The fixed validation split (seed 777), excluded from every training stage |

The per-sample `.npz` records of the main registration and of the first addendum (`results/q1/konsey_*`), and those of the analyses that precede them, are in this repository. Those of the second addendum (3754 files, about 160 MB) are not; they are available from the authors on request. Its analysis outputs and aggregated transfer matrices are included.

The scripts in `paper/figures_v3/` do not run on their own: they call a
drawing engine, a layout and checking tool that the authors use locally and
that is not part of this repository, and one helper module that holds a local
path is left out. The provenance files document the figures without it. For
every number drawn in a figure they give the source file, the key path and the
digest of the source.

Seeds: ResNet-18 runs 1001, 1002, 1003; ViT-Tiny runs 2001, 2002, 2003;
validation split 777; AutoAttack and analysis sampling 42. The seeds of the
other cells are in the cell tables.

The reference sheet and some record keys are labelled in Turkish. Key terms:
`temiz` clean, `gurbuz` robust, `ham` raw (unconditioned), `hedef dogru`
target-correct, `her ikisi dogru` both-correct, `basarili kaynak`
successful-source, `kosum` training run, `cift` run pair, `tohum` seed,
`yayilim` spread, `ozdeslik` identity, `secim` checkpoint selection,
`on kayit` pre-registration, `ek` addendum, `sapma` deviation,
`hucre tablosu` cell table, `dondurulmus` frozen, `sarmalayici` wrapper,
`curutme` refutation (the name of the second addendum's round), `hukum`
verdict, `artik` residual, `kesifsel` exploratory, `betimsel` descriptive,
`kirpilmis` truncated, `ofis` the second machine.

## Reproduce the numbers

```bash
pip install -r requirements.txt    # numpy, scipy, pandas and matplotlib suffice for the analysis
sha256sum -c <(grep -v '^#' REGISTRATION_SHA256SUMS.txt)
# panel decomposition from the per-sample records with the frozen script (CPU, seconds)
python experiments/q1_konsey_ayrisim.py --mod b2 --matris-dizini results/q1/konsey_b2_panel \
    --hucre-tablosu raporlar/konsey_2026-10-29/hucre_tablosu.json --cikti /tmp/b2.json
# reference sheet from the records and stored outputs; overwrites the file in place
python scripts/build_reference_sheet.py
git diff --stat results/C1_REFERANS_FOYU.md
```

What was checked on a copy of this release (Python 3.12, numpy 1.26.4, scipy
1.14.1, CPU only):

- Main registration and first addendum: the frozen script, run on the per-sample
  records, reproduces the stored outputs of the CIFAR-10 panel (`b2`), the
  two-by-two design (`b4`), the attack side (`b5`), CIFAR-100 (`b9`) and
  ImageNetV2 (`b8`) exactly, apart from the time stamp. The calls for the
  other blocks take the matrix directories and the cell table named in the
  `meta` field of each output.
- Reference sheet: 124 of its 130 sections are rebuilt identically. Six are not.
  M8.5 (in part), M8.13, M8.14 and M13.1 read training logs or internal planning
  notes that are not in this repository; the rebuilt sheet says "ARTEFAKT YOK"
  (artefact missing) there. M13.2 and M13.3 are rebuilt with the same values;
  only their notes on whether cited lines of the sheet have moved differ. The
  sheet shipped here is the complete one, so restore it with `git checkout` after a trial.
- Exploratory analyses of 7 November 2026 and the three-term split: the scripts
  `arsiv/b2_yardimci/_curutme_*.py` and
  `experiments/q1_kesif_uc_terimli_ayrisim.py` reproduce the six files in
  `results/q1/curutme_2026-11-07/` exactly, apart from the time stamp.
- Second addendum: sections M14 and M16 are rebuilt from the stored analysis
  outputs. Those outputs cannot be recomputed from this repository, because their
  per-sample records are not in it; the exception is the point estimate of block
  G described above.

`scripts/verify_manuscript_numbers.py` and `scripts/check_manuscript_claims.py`
check the numbers and claims in the manuscript against these records. They
expect the manuscript sources under `paper/manuscript/`, which are not part of
this repository; they are included so that the checks can be rerun once the
paper is published.

## Not included

- Trained checkpoints; available from the authors on request. Checkpoints
  initialized from the semi-weakly supervised (SWSL) ResNet-18 weights are not
  distributed, because those weights carry a non-commercial license.
- The archived adversarial examples used by the calibration runs, the council
  round and the second addendum; available from the authors on request.
- The per-sample `.npz` records of the second addendum; available from the authors on request.
- The text layer of Mahmood et al. (2021), from which
  `experiments/q1_mahmood2021_tablolar.py` reads the tables. The extracted
  tables are included; `scripts/dis_veri_mahmood.py` regenerates the text from
  the public PDF.
- Logs with machine paths, the larger training logs, and the launcher script of
  the first addendum (`scripts/ek_zincir_komutlari.sh`), which holds a local path.

## Release history

- 7 November 2026, first release: main registration, first addendum, their
  deviation log and outputs, the CIFAR-10 campaign records and the analysis code.
- 25 December 2026, second release: the second addendum with its freeze record,
  deviation record, cell tables, scripts, verdict table and analysis outputs;
  the repeat of block B on a second machine (3 December 2026); the exploratory
  analyses of 7 November 2026 and the three-term split; the per-sample records of
  the main registration and the first addendum; the current reference sheet with
  its generator and small inputs; data and provenance files of the current figures.
  The text layer of Mahmood et al. (2021) was removed.

## License

Code is released under the MIT License (see `LICENSE`). The evaluation
records and the generated reference sheet are released under CC BY 4.0.

## Citation

See `CITATION.cff`.
