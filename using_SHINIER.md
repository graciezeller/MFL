# MFL: general workflow for image processing

The majority of this information comes straight from the [SHINIER documentation](https://github.com/Charestlab/shinier) (or see the [online version](https://shinier.readthedocs.io/en/latest/))

## How Joon and Shimin processed their images using SHINE in MATLAB

From email correspondence with Shimin: 

"Here's a quick rundown of how we processed the images:

... In SHINE.m, we set mode = 5, which applies histMatch followed by sfMatch. We chose this mode because we wanted to control both the overall distribution of pixel intensities and the spatial frequency content of the images, rather than matching only one of these properties.

... We ran 16 iterations (it = 16) of these two procedures on the entire image, without separating the figure from the background. All other settings were left at their defaults (rescaling = 1, no SSIM optimization).

One thing worth mentioning is that these two matching procedures can partially interfere with each other. Adjusting the luminance histogram can change the Fourier amplitude spectrum, and vice versa. That's why we used multiple iterations to improve convergence. Since each iteration ends with sfMatch, the final images have matched Fourier amplitude spectra, while their luminance histograms are very close, although not necessarily identical."

Full email [pdf](SF_directions_Shimin.pdf)


## Raw dot arrays

Rather than producing these using MATLAB, Lauren has an open-source option
- [app](https://dot-array-stimulus-toolbox-generator.streamlit.app/)
- [preprint](https://www.psyarxiv.org/preprint/uhsv6/v1)

## Working notes

### SHINIER_TEST

Run order: `gen.txt` → `sf_lum.txt` → `plots.txt`. `contrast.txt` is a separate step whose output is not used by `sf_lum.txt`.

- `gen.txt` generates reference images with specific spatial frequency content ~ TV static
    - 400 × 400 pixels, with low, medium and high SF centered at 0.07, 0.10 and 0.13 cycles/pixel (28, 40 and 52 cycles/image)
    - Saves to `references/` in the current working directory, so run it from the `SHINIER_TEST` folder
- `contrast.txt` adjusts the background intensity of dot stimuli
    - $I_{new} = B + (I_{original}/255)(255 - B)$
    - $B$ is the new background intensity (currently 60)
    - Reads from `raw_images/` and saves to `adjusted_contrast/`
- `sf_lum.txt` (replaces `sf.txt` and `lum.txt`) alternates SF and luminance histogram matching for `N_CYCLES` cycles
    - Cycle 1 starts from `raw_images/`; each later cycle starts from the previous cycle's output
    - Step 1: matches each condition to its own SF reference image, using SHINIER `mode=3`
    - Step 2: matches the luminance histograms of ALL low and high SF images to a common target, recalculated each cycle from that cycle's SF-matched images
    - The histogram step uses the same NumPy method as the former `lum.txt`. It is approximate because pixels sharing a gray level are mapped together
    - Medium SF is excluded by default; add `"medium_SF"` to `CONDITIONS` to include it in the cycles and the common target
- `plots.txt` takes the final images and gives you the mean SF amplitude distributions for high and low SF
    - `N_CYCLES` must match the `sf_lum.txt` run you want to plot
    - Shows the mean and 95% confidence interval for each condition on log-log axes
    - Saves `mean_SF_amplitude_profiles.png` in that run's output folder, prints its location and opens the figure

#### Outputs of `sf_lum.txt`

Everything is saved in `sf_lum_matched_N{N_CYCLES}/`. Rerunning with the same `N_CYCLES` deletes and rebuilds this folder.

| File or folder | Contents |
|---|---|
| `final/{condition}/` | Images after the last cycle |
| `cycles/cycle_XX/sf_matched/{condition}/` | Images after the SF step of each cycle |
| `cycles/cycle_XX/luminance_matched/{condition}/` | Images after the histogram step of each cycle |
| `{condition}_sf_diagnostics_final_cycle.png` | SHINIER processing overview of one image per condition, for the last SF step |
| `cycle_metrics.csv` | Matching quality for each cycle |

#### Cycle metrics

Values are averaged across images. SF metrics are calculated in linear luminance and exclude the zero frequency (mean luminance). `plots.txt` uses pixel values, so its amplitudes are not directly comparable.

| Column | Meaning |
|---|---|
| `cycle` | Cycle number |
| `sf_shape_error_after_sf_step` | Difference from the reference SF profile after the best overall scaling (lower is better) |
| `sf_shape_error_after_lum_step` | The same measure after the histogram step |
| `contrast_ratio_after_lum_step` | Overall SF amplitude relative to the reference (1 = same) |
| `hist_error_after_sf_step` | Largest gap between an image's cumulative histogram and that cycle's target, before the histogram step |
| `hist_error_after_lum_step` | The same measure after the histogram step |
| `pixel_change_from_previous_cycle` | Mean absolute pixel difference from the previous cycle's output (blank for cycle 1, shown as `nan`) |

#### Requirements

- Python packages: `shinier`, `numpy`, `Pillow`, `matplotlib`, `scipy`
- Input PNGs in `raw_images/low_SF/` and `raw_images/high_SF/`, with the same dimensions as the references (400 × 400)
- The `base` path in each script that has one must point to your `SHINIER_TEST` folder
  
### SHINIER_TEST.zip
- `gen.txt` generates reference images with specific spatial frequency content ~ TV static
- `contrast.txt` adjusts the background intensity of dot stimuli
    - $I_{new} = B + (I_{original}/255)(255 - B)$
    - $B$ is the new background intensity
- `sf.txt` matches images against high and low SF reference images, using SHINIER `mode=3`
- `lum.txt` matches the luminance histogram across the ENTIRE set of images, e.g., both high and low SF
- `plots.txt` takes the luminance histogram equated images and gives you the mean SF amplitude distributions for high and low SF

## Step-by-step, how to equalize SF accross images using SHINIER
- To start up the command line interface, run `shinier --show_results --image_index=1` in terminal
- First, it will ask for the file path to the folder of your images. SHINIER expects the raw filepath, so you need to delete the quotation marks that are automatically added, e.g., `'path/path/path'` should be entered as `path/path/path`.
- Next, it will ask for the file path to the folder where the output should be saved.
- ...
- In addition to your new images and a beautiful graph of the spectrum and histogram matching, it will give you output like this:

```python
---- io  ----
input_folder        : /Users/graciezeller/Desktop/Research/CoCo_Lab/Papers, Posters, and Presentations/2026_11_MFL/Stimuli/SHINIER_TEST/raw_images
output_folder       : /Users/graciezeller/Desktop/Research/CoCo_Lab/Papers, Posters, andmPresentations/2026_11_MFL/Stimuli/SHINIER_TEST/output

---- mode  ----
mode                : 8
seed                : None
legacy_mode         : False
iterations          : 1

---- color  ----
as_gray             : False
linear_luminance    : False
rec_standard        : 2
gamut_strategy      : constrain_image_chrominance

---- dithering_memory  ----
dithering           : 0
conserve_memory     : True

---- histogram  ----
hist_optim          : False
hist_specification  : 4
hist_iterations     : 10
target_hist         : AVERAGE

---- fourier  ----
rescaling           : 0
target_spectrum     : AVERAGE
fft_padding_mode    : 0
fft_padding_value   : 300

---- misc  ----
verbose             : 0
```


## Processing modes
Change the mode number (e.g. `opt = Options(mode=3)`) to change image processing. See details below:

| Mode | Operations                        | Description                               |
|------|-----------------------------------|-------------------------------------------|
| 1    | `lum_match`                       | Luminance (mean/std) matching             |
| 2    | `hist_match`                      | Histogram matching                        |
| 3    | `sf_match`                        | Rotational spatial frequency matching     |
| 4    | `spec_match`                      | Full 2D Fourier spectrum matching         |
| 5    | `hist_match → sf_match`           | Histogram, then spatial frequency (this is the setting Joon and Shimin used)         |
| 6    | `hist_match → spec_match`         | Histogram, then spectrum                  |
| 7    | `sf_match → hist_match`           | Spatial frequency, then histogram         |
| 8    | `spec_match → hist_match` (default) | Spectrum, then histogram  |
| 9    | `ie_methods` or `dithering`       | Standalone per-image transform (histogram-derived enhancement or dithering) |

### increasing the number of iterations

**Composite modes (5-8) not achieving perfect matching for both histogram and Fourier simultaneously**
```python
# Solution: Increase iterations for composite modes
options = Options(
    mode=8,  # Spectrum + Histogram
    iterations=5,
)
```

**Scientific Rationale:**
Composite modes (5-8) apply **two sequential transformations** (e.g., spectrum matching followed by histogram matching). Because each transformation modifies the image in ways that can partially undo the effects of the other, a **single pass rarely yields convergence**. As detailed in the original SHINE documentation, **iterative application** of both steps allows the algorithm to progressively minimize residual discrepancies between the desired luminance distribution and spectral amplitude structure.

1. **Sequential Processing**: Each cycle compensates for the distortions introduced by the preceding transformation (e.g., histogram adjustment altering spectral power).
2. **Convergence**: Repeated alternation drives both properties toward their joint target values.
3. **Iterative Refinement**: After several iterations (typically 5), the process reaches a stable equilibrium where further refinement yields negligible improvement.


### Histogram Matching (hist_match)

```python
mode = 2  # hist_match only
```

**What it does (sliding-puzzle analogy).** A histogram is only an *inventory* of shades — how many pixels are black, dark gray, gray, or white — with no information about *where* each one goes. The same inventory can be arranged into completely different pictures: below, the scrambled panel and both faces share the **exact same histogram** (13 / 9 / 106 / 96 pixels). Like a sliding puzzle, histogram matching redistributes an image's pixels to reproduce a *target's* inventory of shades, while preserving each pixel's brightness rank so the original structure is kept.

![](figures/sliding_puzzle.png)

**Available Algorithms:**
- **Exact specification** (`hist_specification=0`): [Coltuc, Bolon & Chassery (2006)](https://www.cin.ufpe.br/~if751/projetos/artigos/Exact%20Histogram%20Specification.pdf) algorithm
- **Specification with noise** (`hist_specification=1`): Legacy version with noise addition

**SSIM Optimization:**
- `hist_optim=1`: SSIM-based optimization ([Avanaki, 2009](https://link.springer.com/article/10.1007/s10043-009-0119-z))
- `hist_iterations`: Number of iterations (default: 10)


### Spatial frequency matching (sf_match)

Equalizes the **mean amplitude per spatial frequency** across images — i.e., the rotational average of the Fourier magnitude spectrum. Image phase (and thus structure) is preserved; only the amplitude envelope is adjusted.

**Algorithm:**
1 Convert images to float [0, 255] (H×W×C).
2. Build the target rotational magnitude profile (provided, or averaged from all inputs).
3. For each image: optionally pad → FFT → replace the radial magnitude profile with the target while keeping the phase → inverse FFT → crop back if padded.
4. Rescale per `options.rescaling` (0 = none, 1 = per-image, 2 = global, 3 = average) and clip to valid range.
5. Store float255 outputs and optionally log/plot spectral diagnostics.
