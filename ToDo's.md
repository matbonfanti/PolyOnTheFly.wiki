### New developments
* possibility of starting initial conditions (both velocities and positions) 
  from a set of snapshots included in a vtr file: read the vtr file and store
  the snapshots, randomly choose one of such snapshots as initial conditions
  of the trajectory

### Code tidying up
* Collect dictionaries for atomic number, atomic weights and atomic labels 
  in a single module