# SHINIER Pipeline Equations

Dec 5, 2026 · @Grace

## Overview and notation

Raw dot images become final stimuli through reference generation, then repeated spatial-frequency (SF) and histogram matching. The SF-matching equations in Step 2 were coded separately and checked on synthetic dot images. Their first-cycle output matched SHINIER 0.2.3 pixel for pixel.

| Symbol | Meaning |
| --- | --- |
| v | Pixel value, 0–255 |
| L | Linear luminance, 0–1 |
| ℱ | 2D Fourier transform |
| r | Spatial frequency, cycles/image |

## Step 1: Build the references (refgen.txt)

Each reference keeps the phase of random noise n (seed 123).

```latex
\phi=\angle\,\mathcal F\{n\},\qquad n\sim\mathcal N(0,1)
```

Its amplitude is a log-Gaussian around the center frequency f\_c (cycles/pixel). Here f is radial frequency, σ = 0.5 octaves and A(0) = 0.

```latex
f=\sqrt{f_x^2+f_y^2},\qquad A(f)=\exp\!\left[-\tfrac12\left(\frac{\log_2(f/f_c)}{\sigma}\right)^{2}\right]
```

Amplitude and phase are combined, then scaled to pixel values.

```latex
g=\mathrm{Re}\,\mathcal F^{-1}\{A\,e^{i\phi}\},\qquad v_{ref}=\mathrm{round}\!\left(127.5+50\,\frac{g}{\max|g|}\right)
```

## Step 2: SF matching (sf\_lum.txt, per condition)

Each image takes its reference's average amplitude at every spatial frequency and keeps its own phase.

**2a. Convert** raw images and references to linear luminance, with s = v/255.

```latex
L=\begin{cases}s/12.92 & s\le0.04045\\ \left(\dfrac{s+0.055}{1.055}\right)^{2.4} & s>0.04045\end{cases}
```

**2b. Decompose** each image into amplitude and phase.

```latex
F=\mathcal F\{L\}=|F|\,e^{i\theta}
```

**2c. Average amplitude in rings**, for both image and reference. R\_r is the set of N\_r Fourier components whose radius rounds to r.

```latex
\bar A(r)=\frac1{N_r}\sum_{(u,v)\in R_r}|F(u,v)|
```

**2d. Rescale each ring**, with k(r) = 0 above 200 cycles/image. This includes r = 0, so the image takes the reference's mean luminance.

```latex
k(r)=\frac{\bar A_{ref}(r)}{\bar A_{img}(r)},\qquad |F'|=k(r)\,|F|
```

**2e. Reconstruct** using the image's own phase.

```latex
L'=\mathrm{Re}\,\mathcal F^{-1}\{|F'|\,e^{i\theta}\}
```

**2f. Limit the range.** If more than 1% of pixels fall outside 0–1, contrast first shrinks around the mean μ. α is chosen so about 1% would fall outside; otherwise α = 1.

```latex
L''=\mathrm{clip}\big(\mu+\alpha(L'-\mu),\,0,\,1\big)
```

**2g. Convert back** to 8-bit pixel values.

```latex
s'=\begin{cases}12.92\,L'' & L''\le0.0031308\\ 1.055\,L''^{1/2.4}-0.055 & \text{otherwise}\end{cases}\qquad v'=\mathrm{round}(255s')
```

## Step 3: Histogram matching (all conditions pooled)

Every image is remapped toward one shared gray-level distribution. For image i of M, h\_i(k) is the proportion of pixels at gray level k.

```latex
C_i(k)=\sum_{j\le k}h_i(j)
```

The shared target is the average cumulative histogram.

```latex
C_T(k)=\frac1M\sum_{i=1}^{M}C_i(k)
```

Each pixel is remapped, using linear interpolation for the inverse.

```latex
v''=\mathrm{round}\big(C_T^{-1}(C_i(v'))\big)
```

## Step 4: Repeat and measure

Steps 2 and 3 repeat for N cycles. v(0) is the raw image and v(N) is the final output.

```latex
v^{(n)}=\text{Histogram}\big(\text{SF}(v^{(n-1)})\big),\qquad n=1,\dots,N
```

Metrics in cycle\_metrics.csv are averaged across images. Here a and t are the image and reference ring-amplitude vectors for r = 1–200.

| Metric | Equation |
| --- | --- |
| Best gain | γ = (a · t) / (a · a) |
| SF shape error | ‖γa − t‖ / ‖t‖ |
| Contrast ratio | 1 / γ |
| Histogram error | max over k of abs(C\_img(k) − C\_T(k)) |
| Pixel change | mean of abs(v(n) − v(n−1)) |

## Step 5: Relative energy (corrected plots.txt)

The plot shows how each image's contrast energy is distributed across spatial frequencies. Final images are first converted to linear luminance (Step 2a).

```latex
E(r)=\sum_{R_r}\big|\mathcal F\{L-\bar L\}\big|^2,\qquad p(r)=\frac{E(r)}{\sum_{j=1}^{200}E(j)}
```

Each condition shows the mean and 95% confidence interval over its n images. SD is the standard deviation across images.

```latex
\bar p(r)\pm t_{0.975,\,n-1}\frac{SD(r)}{\sqrt n}
```

Cycles per degree follow from image width w and viewing distance d.

```latex
\theta_{deg}=2\arctan\frac{w}{2d},\qquad \text{c/deg}=\frac{r}{\theta_{deg}}
```

## Side branch: contrast adjustment (contrast.txt)

This step is not part of the pathway above. It raises the background to B = 60 while white stays white. The code drops any decimal part when saving.

```latex
v_{new}=B+\frac{v}{255}(255-B),\qquad B=60
```
