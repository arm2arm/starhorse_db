# StarHorse
Example notebooks for accessing the StarHorse datasets: https://arxiv.org/abs/1904.11302 (earlier StarHorse release).

The data location:

*  https://gaia.aip.de - ADQL/PostgreSQL/TAP 
*  https://data.aip.de/starhorse - FITS/HDF5/CSV


## StarHorse 2026 (SH26)

**Paper:** A. Khalatyan, F. Anders, C. Chiappini, A. B. A. Queiroz, S. Nepal & G. Limberg (2026),
*Updated StarHorse results for Gaia DR3 stars: Sharper maps of the inner Milky Way and beyond*,
in *Highlights of Spanish Astrophysics XIII, Proceedings of the XVII Scientific Meeting of the Spanish Astronomical Society* (Tarragona, Spain); [arXiv:2612.38859](https://arxiv.org/abs/2612.38859).

**Data release:** [doi:10.17876/data/2026_1](https://doi.org/10.17876/data/2026_1). Citation metadata: [CITATION.cff](CITATION.cff).

The catalogue contains **375,328,032 converged stars** (93.3 % of the 402,121,784 Gaia DR3 sources with G < 18.5 mag):
**204,239,475** with `SHBOOST = True` and **171,088,557** with `SHBOOST = False`; the recommended clean selection
(`sh26_out_new == '0000'`) contains **336,482,914** stars (90 % of the converged catalogue).

New notebooks for the **SH26** public release (`sh26_public_v121126`) and its per-star posterior GMM companion (`sh26_gmm_v1`):

* [sh26_data_access.ipynb](sh26_data_access.ipynb) — read the 46-column SH26 catalogue from `s3://sh26/sh26_public_v121126/` (anonymous read-only), apply the recommended `sh26_out_new == '0000'` selection, and plot a colour–magnitude diagram and parameter distributions.
* [sh26pdf_gmm_plot.ipynb](sh26pdf_gmm_plot.ipynb) — read the `sh26pdf` bucket (`s3://sh26pdf/sh26_gmm_v1/`), reconstruct the 4-D Gaussian-mixture posterior for one star and plot its marginal PDFs against the published quantiles.
* [sh26pdf_gmm_corner.ipynb](sh26pdf_gmm_corner.ipynb) — full 4-D corner plots for three example stars: mixture density credible regions (68/95/99.7 %), 1-sigma component ellipses, marginal PDFs and published 16/50/84 percentiles.

Example corner plot (source_id `315284959550848`, tile `hp00000`):

![SH26 GMM corner example](img/sh26_gmm_corner_example.png)

Good vs bad GMM-fit examples (tile `hp00000`; left: GOOD 1–3, right: BAD 1–3; quality score = max |q_mix − q_pub| / (q84_pub − q16_pub) over q16/q50/q84 and the four parameters):

![SH26 GMM good vs bad examples](img/sh26_gmm_examples_good_vs_bad.png)

S3 layout (public, anonymous read-only):

| bucket | prefix | contents |
|---|---|---|
| `sh26` | `sh26_public_v121126/` | 12,288 HEALPix level-5 tiles, 375,328,032 rows, 46 columns |
| `sh26` | `sh26_public_v121126_hpix/` | adaptive hierarchical HEALPix layout, 1,689 regions |
| `sh26pdf` | `sh26_gmm_v1/` | per-star 4-D posterior GMM, 12,288 tiles, 68 columns |

Endpoint: `https://s3.data.aip.de:9000` (region `de-ost-aip`).


# Dataset version
* 10.07.2019: **v0.5**

# Usage
## On the machine with Jupyter
  ```
   git https://github.com/arm2arm/starhorse_db.git 
   cd starhorse_db
   pip install -r requirements.txt
   jupyter notebook 
  ```
## running examples on the https://mybinder.org
* open the link https://gke.mybinder.org/
* add to the field '**GitHub repository name or URL**'  https://github.com/arm2arm/starhorse_db
* press the **launch** button

## Or direct buttons
- [cmd_from_db](cmd_from_db.ipynb):[![MyBinder](https://mybinder.org/badge.svg)](https://mybinder.org/v2/gh/arm2arm/starhorse_db/master?filepath=cmd_from_db.ipynb)
 [![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/blue?icon=terminal)](https://colab.research.google.com/github/arm2arm/starhorse_db/blob/master/cmd_from_db.ipynb)
 - [cmd_from_db_chunking](cmd_from_db_chunking.ipynb):[![MyBinder](https://mybinder.org/badge.svg)](https://mybinder.org/v2/gh/arm2arm/starhorse_db/master?filepath=cmd_from_db_chunking.ipynb)
 [![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/blue?icon=terminal)](https://colab.research.google.com/github/arm2arm/starhorse_db/blob/master/cmd_from_db_chunking.ipynb)
 - [sh21viz](sh21viz.ipynb):[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/arm2arm/starhorse_db.git/HEAD)
 [![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/blue?icon=terminal)](https://colab.research.google.com/github/arm2arm/starhorse_db/blob/master/sh21viz.ipynb)
