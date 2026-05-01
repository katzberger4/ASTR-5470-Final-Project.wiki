## Time Evolution

The N-body system evolves according to:

<p align="center">
<img src="https://latex.codecogs.com/svg.image?\frac{d}{dt}\begin{bmatrix}\mathbf{r}\\\mathbf{v}\end{bmatrix}=\begin{bmatrix}\mathbf{v}\\\mathbf{a}(\mathbf{r})\end{bmatrix}">
</p>

At each timestep:

    accelerations are computed

    velocities are half‑stepped

    positions are updated

    external potentials are applied

    velocities are finalized

Continue to [[Stream Formation Physics]].