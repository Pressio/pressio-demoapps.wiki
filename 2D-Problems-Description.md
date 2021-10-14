## Euler Smooth
Mesh:
```
python create_full_mesh_for.py --problem euler2dsmooth_s{3,5,7} -n Nx Ny --outDir ...
```
C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Euler2d::PeriodicSmooth;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Euler2d.PeriodicSmooth, order)
```
Other details: 
  - IC: `\rho = 1 + 0.2*sin(\pi (x+y)), u = 1, v = 1, p = 1`
  - Domain is [-1,1]^2 with periodic BC
  - Analytical density at time `t` : `\rho = 1 + 0.2*sin(\pi (x+y - 2 t))`
  - Typically, integration is performed for `t \in (0, 2.)`.

- Representative *density* plot at `t=2` using a 100x100 mesh with Weno3 and RK4 time integration:
<img src="https://github.com/Pressio/pressio-demoapps/blob/develop/figures/wiki_2d_smooth_density.png" width="60%">


<br> 

## Kelvin Helmholtz
Mesh:
```
python create_full_mesh_for.py --problem euler2dKelvinHelmholtz_s{3,5,7} -n Nx Ny --outDir ...
```
C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Euler2d::KelvinHelmholtz;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Euler2d.KelvinHelmholtz, order)
```
Other details: 
  - Domain is `\Omega = \Omega_1 \cup \Omega_2 = [-5,5]^2` with periodic BC
  - `\Omega_1 = [-5,5] \times [-2 + \cos( 0.8 \pi x) , 2 + \cos(0.8 \pi x)]`
  - `\Omega_2': Rest of domain
  - `Omega_1` : `\rho = 2, u = 0.5, v = 0, p = 2.5`
  - `Omega_2`: `\rho = 1, u = -0.5, v = 0, p = 2.5`
  - Time integration performed for 2.5 flow through units, `t \in (0, 50)`.
  - Mach number in `Omega_1` : `M_{\infty} = 0.377964`
  - Mach number in `Omega_2` : `M_{\infty} = 0.267261`
  - This problem is often *unstable* for a standard Galerkin ROM
- Representative *density* plot at `t=50` using a 256x256 mesh with Weno5 and RK4 time integration:
<img src="https://github.com/Pressio/pressio-demoapps/blob/develop/figures/wiki_2d_kelvin_helmholtz_density.png" width="60%">


<br> 


## Sedov Version 1 (full wave simulated, no symmetry exploited)
Mesh:
```
python create_full_mesh_for.py --problem sedov2d_s{3,5,7} -n Nx Ny --outDir ...
```
C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Euler2d::SedovFull;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Euler2d.SedovFull, order)
```
Other details: 
  - [Reference source](https://www.researchgate.net/publication/260967068_GENASIS_General_Astrophysical_Simulation_System_I_Refinable_Mesh_and_Nonrelativistic_Hydrodynamics)

  - IC is a high pressure concentrated small spherical region of radius `R = 2. * min(dx, dy)`
    - `r<=R`:  `\rho =1, u = 0, v = 0, p = (\gamma-1)/(pi*R*R)`
    - `r>R   `: `\rho =1, u = 0, v = 0, p = 5e-5`

    `dx, dy` are the cell widths and the factor of 2 is used to spread the source over 2 cells for numerical reasons, and `r = sqrt(x^2+y^2)` is the distance from the origin.
  - Domain is [-1.2, 1.2]^2 with homogeneous Neumann BC on all boundaries
  - Typically, integration is performed for `t \in (0, 1.)`.

- Representative *pressure* plot at `t=0.2` using a 200x200 mesh with Weno3 and SSPRK3 time integration:

<img src="https://github.com/Pressio/pressio-demoapps/blob/develop/figures/wiki_2d_sedov_pressure.png" width="60%">

<br> 




## Sedov Version 2 (exploit symmetry to simulate only one quadrant)
Setup taken by combining [source1](https://reader.elsevier.com/reader/sd/pii/S002199911400477X?token=658F08D28B5C7A6A97E6F4478FD494699F3C8DF23970A256F06E501B7B136F9A6A540EEA749F28AC2AF4A6A7993A8517&originRegion=eu-west-1&originCreation=20210611123033) and [source2](http://flash.uchicago.edu/site/flashcode/user_support/flash_ug_devel/node184.html#SECTION010114000000000000000)
Mesh:
```
python create_full_mesh_for.py --problem sedov2dsym_s{3,5,7} -n Nx Ny --outDir ...
```
C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Euler2d::SedovSymmetry;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Euler2d.SedovSymmetry, order)
```
Other details:
  - IC involves a small spherical region of radius `R = 3. * min(dx, dy)` with high pressure
    - `r<=R`:  `\rho =1, u = 0, v = 0, p = ((\gamma-1)*0.851072)/(pi R^2)`
    - `r>R   `: `\rho =1, u = 0, v = 0, p = 2.5e-5`
  - Domain is [0.0, 1.2]^2 with reflective BC on `y=0` and `x=0` and homogeneous Neumann for `x=1.2` and `y=1.2`
  - Typically, integration is performed for `t \in (0, 1.)`.

<br> 

## Riemann
Mesh:
```
python create_full_mesh_for.py --problem riemann2d_s{3,5,7} -n Nx Ny --outDir ...
```
C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Euler2d::Riemann;
constexpr auto icId   = /*integer to set IC: 1,2, see below*/
auto problem          = pda::createProblemEigen(meshObj, probId, order, icId);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
icId    = # integer to set IC: 1,2, see below
problem = pda.createProblem(meshObj, pda.Euler2d.Riemann, order, icId)
```
- Domain is [0.0, 1.0]^2 with homogeneous Neumann on all boundaries
- various initial conditions are supported:
- IC when icId==1 taken from page 15 of [this paper](https://www.researchgate.net/publication/269636534_A_Compact_Third-Order_Gas-Kinetic_Scheme_for_Compressible_Euler_and_Navier-Stokes_Equations):
    - `x>=0.5, y>=0.5`: `\rho = 0.5313, u = 0, v = 0, p = 0.4`
    - `x<0.5,  y>=0.5`:  `\rho = 1, u = 0.7276., v = 0, p = 1`
    - `x<0.5,  y<0.5`:  `\rho = 0.8, u = 0, v = 0., p = 1`
    - `x>0.5,  y<0.5`:  `\rho = 1., u = 0, v = 0.7276, p = 1`
    - Time integration is performed for `t \in (0, 0.2)`.

- IC when icId==2 which is configuration 3 of [this paper](http://www.amsc-ouc.ac.cn/Files/Papers/2016_Don_Hybrid%20Compact-WENO%20finite%20difference%20scheme%20with%20conjugate%20Fourier%20shock%20detection%20algorithm%20for%20hyperbolic%20conservation%20laws.pdf):
    - `x>=0.8, y>=0.8`: `\rho = 1.5, u = 0, v = 0, p = 1.5`
    - `x<0.8,  y>=0.8`:  `\rho = 0.5323, u = 1.206, v = 0, p = 0.3`
    - `x<0.8,  y<0.8`: `\rho = 0.138, u = 1.206, v = 1.206, p = 0.029`
    - `x>0.8,  y<0.8`: `\rho = 0.5323, u = 0, v = 1.206, p = 0.3`
    - Time integration is performed for `t \in (0, 0.8)`.


- Representative *density* plot at `t=0.8` starting from icId=2 with Weno5, SSPRK3 time integration:

<img src="https://github.com/Pressio/pressio-demoapps/blob/main/figures/wiki_2d_riemann_density.png" width="60%">

<br> 

## Double Mach reflection
NOTE: Currently, this problem only works for first order and Weno3 inviscid flux reconstruction.

Mesh:
```
python create_full_mesh_for.py --problem doublemach2d_s{3,5} -n Nx Ny --outDir ...
```
C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/; // for now, only first order and Weno3
constexpr auto probId = pda::Euler2d::DoubleMachReflection;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction # for now, only first order and Weno3
problem = pda.createProblem(meshObj, pda.Euler2d.DoubleMachReflection, order)
```
Other details:
  - [Reference](http://flash.uchicago.edu/site/flashcode/user_support/flash_ug_devel/node184.html#SECTION010116000000000000000)
  - IC is a Mach 10 shock in air tilted by an angle, see page above.
  - Domain is [0.0, 4.0]x[0.0, 1.0]; for BC see link above.
  - Typically, integration is performed for `t \in (0, 0.25)`.

- Representative *density* plot at `t=0.25` using a 600x150 mesh with Weno3 and SSPRK3 time integration:

<img src="https://github.com/Pressio/pressio-demoapps/blob/develop/figures/wiki_2d_dmr_density.png" width="80%">

<br> 

## Wind tunnel with step
- coming soon


## Shallow water equations
Mesh:

```
python create_full_mesh_for.py --problem swe2dSlipWall_s{3,5,7} -n Nx Ny --outDir ...

```
C++ synopsis:

```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Swe2d::SlipWall;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```

Python synopsis:

```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Swe2d.SlipWall, order)
```

Other details: 

  - Simulates the 2D shallow water equations with conservative variables
  - IC: ` h = 1 + 1/8 exp( -(x-1)^2 - (y-1)^2) , u = v = 0`
  - Domain is [-5,5]^2 with slip-wall BCs

- Representative *height* plot as a function of time at `x=y=0` using a 65x65 mesh with Weno5 and RK4 time integration:
<img src="https://github.com/Pressio/pressio-demoapps/blob/develop/figures/wiki_2dswe_height.png" width="60%">
<br> 

