## Overview

Over the lifetimes of dwarf galaxy satellites of the Milky Way, tidal disruption forces may become strong enough to produce extended tails called stellar streams (Helmi & White 1999). Galaxy formation models predict large numbers of stellar streams from Milky Way satellites (Helmi 2020), making it important to understand how they evolve.

This N-body integrator uses the settings from Yang et al. (2026) to track the motion of stars during the tidal disruption of dwarf galaxies with different morphologies.

The simulation framework:

    loads particles

    computes accelerations

    advances the system with a leapfrog integrator

    applies external potentials

    saves snapshots

    tracks energy, momentum, and center-of-mass motion

Continue to [[Equations and Integrator]].