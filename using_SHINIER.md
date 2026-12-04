MFL: general workflow for image processing

For detailed documentation, see [https://shinier.readthedocs.io/en/latest/](https://shinier.readthedocs.io/en/latest/) or [https://github.com/Charestlab/shinier](https://github.com/Charestlab/shinier)

## Step-by-step, how to equalize SF accross images
- To start up the command line interface, run `shinier --show_results --image_index=1` in terminal
- First, it will ask for the file path to the folder of your images. SHINIER expects the raw filepath, so you need to delete the quotation marks that are automatically added, e.g., `'path/path/path'` should be entered as `path/path/path`.
- Next, it will ask for the file path to the folder where the output should be saved.
- ...

## Processing modes
Change the mode number (e.g. `opt = Options(mode=3)`) to change image processing. See details below:

| Mode | Operations                        | Description                               |
|------|-----------------------------------|-------------------------------------------|
| 1    | `lum_match`                       | Luminance (mean/std) matching             |
| 2    | `hist_match`                      | Histogram matching                        |
| 3    | `sf_match`                        | Rotational spatial frequency matching     |
| 4    | `spec_match`                      | Full 2D Fourier spectrum matching         |
| 5    | `hist_match → sf_match`           | Histogram, then spatial frequency         |
| 6    | `hist_match → spec_match`         | Histogram, then spectrum                  |
| 7    | `sf_match → hist_match`           | Spatial frequency, then histogram         |
| 8    | `spec_match → hist_match` (default) | Spectrum, then histogram (recommended)  |
| 9    | `ie_methods` or `dithering`       | Standalone per-image transform (histogram-derived enhancement or dithering) |
