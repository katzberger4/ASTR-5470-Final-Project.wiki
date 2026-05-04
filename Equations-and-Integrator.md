## Equations and Integrator

Each particle has a position vector, velocity vector, mass, and softening length. The gravitational acceleration between particles is:

<p align="center">
<img src="https://latex.codecogs.com/svg.image?\mathbf{a}_i=-Gm_j\frac{\mathbf{r}_i-\mathbf{r}j}{(r{ij}2+\epsilon2)^{3/2}}.">
</p>

The leapfrog drift–kick–drift scheme is implemented as:

<p align="center">
<img src="https://latex.codecogs.com/svg.image?\mathbf{v}_i(t+\frac{\Delta%20t}{2})=\mathbf{v}_i(t)+\frac{\Delta%20t}{2}\mathbf{a}_i(t),">
</p>

<p align="center">
<img src="https://latex.codecogs.com/svg.image?\mathbf{r}_i(t+\Delta%20t)=\mathbf{r}_i(t)+\Delta%20t\,\mathbf{v}_i(t+\frac{\Delta%20t}{2}),">
</p>

<p align="center">
<img src="https://latex.codecogs.com/svg.image?\mathbf{v}_i(t+\Delta%20t)=\mathbf{v}_i(t+\frac{\Delta%20t}{2})+\frac{\Delta%20t}{2}\mathbf{a}_i(t+\Delta%20t).">
</p>

Continue to [[External Potentials]].