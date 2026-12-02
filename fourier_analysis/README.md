# Fourier Analysis: series, transforms and modes

Any reasonable function can be written as a sum of sine and cosine waves. Fourier analysis describes a function by **how much of each wave it contains** instead of point by point.

This is the second toolbox, alongside [`vector_calculus/`](../vector_calculus/README.md), for the PDEs in [`partial_differential_eq/`](../partial_differential_eq/README.md). The key fact is that sine waves are **eigenfunctions of the Laplacian**, $\nabla^2\sin(kx) = -k^2\sin(kx)$. Every PDE built on $\nabla^2$ therefore splits into one simple equation per wave.

![Learning path](../vector_calculus/learning_path.svg)

| Notebook | Colab |
|---|---|
| [Fourier_Analysis.ipynb](Fourier_Analysis.ipynb) | [open](https://colab.research.google.com/github/agugun/nxlc/blob/main/fourier_analysis/Fourier_Analysis.ipynb) |

Every figure uses the same INPUT → PROCESS → OUTPUT layout as the other notebooks, and every code cell prints a check against an exact answer.

## Part 1: Fourier series

$$f(x) = \sum_{n\ge1} B_n\sin\frac{n\pi x}{L}, \qquad B_n = \frac{2}{L}\int_0^L f(x)\sin\frac{n\pi x}{L}\,dx$$

| Idea | What the notebook shows |
|---|---|
| projection and orthogonality | $B_n$ is the "dot product" of $f$ with one sine; different sines are perpendicular ($\frac{2}{L}\int\sin_m\sin_n = \delta_{mn}$) |
| smoothness sets the decay | jump (square) $\sim 1/n$, kink (triangle) $\sim 1/n^2$, smooth bump faster than any power; fitted exponents −1.000 and −2.000 |
| Gibbs phenomenon | partial sums overshoot a jump by 8.95% however many terms are kept; the peak only moves closer to the jump ($\propto 1/N$) |
| Parseval | $\frac{2}{L}\int f^2 = \sum B_n^2$ |

## Part 2: Discrete transforms

| Idea | What the notebook shows |
|---|---|
| DFT as correlation | multiplying a signal by a test wave and summing finds the waves inside it (5 Hz and 12 Hz recovered with amplitudes 1.01 and 0.50 from a noisy signal) |
| FFT | the same result as the $N^2$ matrix product, but $N\log N$ cost (~150x faster at $N$ = 2048) |
| aliasing | a 9 Hz wave sampled at 10 Hz is indistinguishable from 1 Hz; only frequencies below $f_s/2$ are seen correctly |
| DST type 1 | gives the sine-series coefficients straight from grid samples; this is what `dstn` does in the PDE notebooks |

## Part 3: Fourier modes and numerical methods

| Idea | What the notebook shows | Used in |
|---|---|---|
| discrete Laplacian eigenvalues | the 3-point stencil scales $\sin(kx)$ by $-\frac{4}{h^2}\sin^2\frac{kh}{2}$: close to $-k^2$ for smooth modes, too small for fine ones | all finite-difference solvers |
| one equation per mode | heat $e^{-\alpha k^2 t}$, wave $\cos(ckt)$, Laplace $\sinh(ky)/\sinh(kL)$ | analytical solutions in steps 4–6 |
| von Neumann stability (heat) | $G = 1 - 4r\sin^2(\theta/2)$, so $r \le \tfrac12$; noise of 1e-8 grows into a zig-zag at $r$ = 0.55 | `Diffusion_Equation` |
| von Neumann stability (wave) | largest $|G|$ stays at 1 up to $C = 1$ and jumps above it: the CFL condition | `Wave_Equation` |
| Jacobi convergence | the error in mode $(m, n)$ shrinks by $\tfrac12[\cos m\pi h + \cos n\pi h]$ per sweep; slowest $\cos\pi h$ | `Laplace_Poisson_Equation` Part 2 |

## Running the notebook

Runs top to bottom with `numpy`, `scipy` and `matplotlib`. Use the Colab link above, or run it locally in Jupyter or VS Code.
