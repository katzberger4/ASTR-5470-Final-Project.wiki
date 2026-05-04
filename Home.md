# N-body Integrator for Stellar Stream Formation

This N-body integrator includes a Python script to run a stream simulation and three tests of energy conservation, angular momentum, and the orbits and radial profiles.

1. INITIAL CONDITIONS
   - Generate pos0 (N,3)
   - Generate vel0 (N,3)
   - Assign masses (default = 1)
   - ParticleSet(pos0, vel0)

2. SIMULATION CONFIGURATION
   - t_start, t_end
   - dt
   - softening
   - SimulationConfig

3. POTENTIALS
   - ExternalPotential
   - ProgenitorPotential
      - M0, r_s, c
      - orbit_fn(t) for COM motion

4. N-BODY SIMULATION
   - NBodySimulation(
        config,
        particles,
        external,
        progenitor
     )
   - Integrate from t_start -> t_end
   - Output:
       times
       positions
       velocities

5. TEST-SPECIFIC ANALYSIS
   - Stream Formation (Main Simulation)
      - Use final snapshot
      - Plot x-y distribution

   - Energy Conservation (Test 1)
      - Compute total energy every 'stride'
      - Compute relative error
      - Plot ΔE/E

   - Angular Momentum (Test 2)
      - Compute L = Σ m (r × v)
      - Track |L| over time
      - Plot |L|

   - Orbit + Radial Profiles (Test 3)
      - Plot orbits in x-y plane
      - Compute r_initial, r_final
      - Plot histograms

6. OUTPUT FILES
   - stream.png
   - energy_conservation.png
   - angular_momentum.png
   - orbits_xy.png
   - radial_profiles.png
   - Console diagnostics

Continue to [[Overview]].
