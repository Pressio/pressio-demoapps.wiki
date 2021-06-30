NOTE: Currently, 3D problems only support **first order** or **Weno3** inviscid flux reconstruction. <br> 
We are working on higher orders, and will update this documentation when those are ready.

## Euler Smooth
- [Reference source](https://www.sciencedirect.com/science/article/pii/S0021999117307830): note that in the original paper, they used v = -0.5, while we use v = 1 (see IC below)
- Mesh:
```
python create_full_mesh_for.py --problem euler3dsmooth_s{3,5} -n Nx Ny Nz --outDir ...
```
- C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = pda::InviscidFluxReconstruction::FirstOrder; //or Weno3
constexpr auto probId = pda::Euler3d::PeriodicSmooth;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
- Python synopsis:
```py
import pressiodemoapps as pda
order   = pda.InviscidFluxReconstruction.FirstOrder # or Weno3
problem = pda.createProblem(meshObj, pda.Euler3d.PeriodicSmooth, order)
```
- IC: `\rho = 1 + 0.2*sin(\pi (x+y+z)), u = 1, v = 1, w = 1, p = 1`
- Domain is [-1,1]^3 with periodic BC
- Analytical density at time `t` : `\rho = 1 + 0.2*sin(\pi (x+y+z - 3 t))`
- Typically, integration is performed over `t \in (0, 2.)`.


## Sedov (exploit symmetry to simulate only 1/8)
- Mesh:
```
python create_full_mesh_for.py --problem sedov3dsym_s{3,5} -n Nx Ny Nz --outDir ...
```
- C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = pda::InviscidFluxReconstruction::FirstOrder; //or Weno3
constexpr auto probId = pda::Euler3d::SedovSymmetry;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
- Python synopsis:
```py
import pressiodemoapps as pda
order   = pda.InviscidFluxReconstruction.FirstOrder # or Weno3
problem = pda.createProblem(meshObj, pda.Euler3d.SedovSymmetry, order)
```
- IC involves a small spherical region of radius `R = 3. * min(dx, dy)` with high pressure
  - `r<=R`:  `\rho = 1, u = 0, v = 0, p = (4 (\gamma-1) 0.851072)/(4 pi R^3)`
  - `r>R   `: `\rho = 1, u = 0, v = 0, p = 2.5e-5`
- Domain is [0.0, 1.2]^3 with reflective BC on `x=y=z=0`, and homogeneous Neumann on the others.
- Typically, integration is performed over `t \in (0, 1.)`.
