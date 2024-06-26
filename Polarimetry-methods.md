<img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/microscope.png" alt=" " width="30"/> 


- `1PF`: one-photon fluorescence
   - variables: (&rho;, &psi;)
- `CARS`: coherent anti-Stokes Raman scattering 
   - variables: (&rho;, S<sub>2</sub>, S<sub>4</sub>)
- `SRS`: stimulated Raman scattering 
   - variables: (&rho;, S<sub>2</sub>, S<sub>4</sub>)
- `SHG`: second-harmonic generation
   - variables: (&rho;, S<sub>SHG</sub>)
- `2PF`: two-photon fluorescence
   - variables: (&rho;, S<sub>2</sub>, S<sub>4</sub>)
- `4POLAR 2D`: 2D 4POLAR fluorescence 
   - variables: (&rho;, &psi;)
- `4POLAR 3D`: 3D 4POLAR fluorescence (beta)
   - variables: (&rho;, &psi;, &eta;)

The colormap for &rho; is `hsv` (and `colorwheel` from [Colorcet](https://colorcet.holoviz.org/) for colorblind-friendly visualization). 

The colormap for &psi;, S<sub>2</sub>, S<sub>4</sub>, S<sub>SHG</sub> is `jet` (and `viridis` for colorblind-friendly visualization). 

The colormap for &eta; is `plasma`.   