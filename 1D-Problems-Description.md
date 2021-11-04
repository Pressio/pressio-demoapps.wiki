## Linear advection
Mesh:
```
python create_full_mesh_for.py --problem linadv1d_s<stencilSize> -n <N> --outDir ...
```
where `N` is the number of cells you want and `<stencilSize> = 3 or 5 or 7`. 

C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value of pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Advection1d::PeriodicLinear;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Advection1d.PeriodicLinear, order)
```
Other details:
  - IC: `\phi = sin(\pi x)`
  - Domain is [-1,1] with periodic BC
  - Typically, integration is performed over `t \in (0, 2*k)` where k is 1 or 2 or 3 ...

<br>

## Euler Smooth
Mesh:
```
python create_full_mesh_for.py --problem euler1dsmooth_s<stencilSize> -n <N> --outDir ...
```
where `N` is the number of cells you want and `<stencilSize> = 3 or 5 or 7`. 

C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Euler1d::PeriodicSmooth;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Euler1d.PeriodicSmooth, order)
```
Other details: 
  - [Reference](https://www.proquest.com/openview/ef6ab9a87e7563ad18e56c2f95f624d8/1?pq-origsite=gscholar&cbl=2032364)
  - IC: `\rho = 1 + 0.2*sin(\pi x), u = 1, p = 1`
  - Domain is [-1,1] with periodic BC
  - Analytical density at time `t` : `\rho = 1 + 0.2*sin(\pi (x-t))`
  - Typically, integration is performed over `t \in (0, 2)`.

<br>

## Sod
Mesh:
```
python create_full_mesh_for.py --problem sod1d_s<stencilSize> -n <N> --outDir ...
```
where `N` is the number of cells you want and `<stencilSize> = 3 or 5 or 7`. 

C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Euler1d::Sod;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Euler1d.Sod, order)
```
Other details:
  - [Reference](https://iopscience.iop.org/article/10.1086/317361)
  - IC:
    - `x<=0`: `\rho =1, u = 0, p = 1`
    - `x>0   `: `\rho =0.125, u = 0, p = 0.1`
  - Domain is [-0.5, 0.5] with homogeneous Neumann BC
  - Typically, integration is performed over `t \in (0, 0.2)`.


<br>

## Lax
Mesh:
```
python create_full_mesh_for.py --problem lax1d_s<stencilSize> -n <N> --outDir ...
```
where `N` is the number of cells you want and `<stencilSize> = 3 or 5 or 7`. 

C++ synopsis:
```c++
namespace pda = pressiodemoapps;
constexpr auto order  = /*value from pda::InviscidFluxReconstruction*/;
constexpr auto probId = pda::Euler1d::Lax;
auto problem          = pda::createProblemEigen(meshObj, probId, order);
```
Python synopsis:
```py
import pressiodemoapps as pda
order   = # value from pda.InviscidFluxReconstruction
problem = pda.createProblem(meshObj, pda.Euler1d.Lax, order)
```
Other details: 
  - [Reference](https://www.researchgate.net/publication/274407416_Finite_Difference_Hermite_WENO_Schemes_for_Hyperbolic_Conservation_Laws)
  - IC:
    - `x<=0`: `\rho = 0.445,  u = 0.698, p = 3.528`
    - `x>0   `: `\rho = 0.5, u = 0., p = 0.571`
  - Domain is [-5.0, 5.0] with homogeneous Neumann BC
  - Time integration is performed over `t \in (0, 1.3)`.
