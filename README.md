# Neural Decoding of Cursor Position

Probability, Project 2. Dylan J Boles and [teammate name].

This project predicts a monkey's 2D cursor position from the firing activity of
neurons recorded in motor cortex, the same idea used in brain-computer
interfaces. We compare three decoders and score each one on held-out data with r².

- Linear regression
- Wiener filter
- Kalman filter

## Data

Nonhuman Primate Reaching with Multichannel Sensorimotor Cortex Electrophysiology
(O'Doherty, Cardoso, Makin & Sabes, 2020): https://doi.org/10.5281/zenodo.3854034

The `.mat` files are too large for GitHub, so they are **not** included in this
repo (they are listed in `.gitignore`). To run the notebooks:

1. Download these two sessions from the [Zenodo page](https://zenodo.org/record/3854034):
   - `indy_20160407_02.mat`
   - `indy_20161027_03.mat`
2. Put them in the `data/` folder.

`data/refh_results.csv` holds the reference results from the original paper
(Makin et al., 2018), which we compare against.

## Setup

```
pip install -r requirements.txt
```

The `.mat` files are MATLAB v7.3 format, so they are read with the `mat73` package
instead of `scipy.io.loadmat`.

## Method

- Spike times are binned into 16 ms bins, and the cursor position is aligned to
  the bins.
- Each decoder is trained on the first `num_training_samples` bins and tested on
  the remaining bins, following `refh_results.csv`.
- Performance is measured with r² on the test bins.

## Repo layout

```
data/            refh_results.csv (the .mat files go here but are ignored by git)
notebooks/       analysis notebooks, one per task
README.md
requirements.txt
```

## References

- Makin, J. G., O'Doherty, J. E., Cardoso, M. M. B., & Sabes, P. N. (2018).
  Superior arm-movement decoding from cortex with a new, unsupervised-learning
  algorithm. *Journal of Neural Engineering*, 15(2), 026010.
  https://doi.org/10.1088/1741-2552/aa9e95
- Wu, W., et al. (2003). Neural decoding of cursor motion using a Kalman filter.
  *NIPS 2003*.
