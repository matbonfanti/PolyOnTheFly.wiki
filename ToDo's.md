### New developments to implement
* possibility of starting initial conditions (both velocities and positions) 
  from a set of snapshots included in a vtr file: read the vtr file and store
  the snapshots, randomly choose one of such snapshots as initial conditions
  of the trajectory
* possibility of starting initial velocities according to maxwell-boltzmann
  distribution to speed up equilibration process
* in case of RPMD, speed up equilibration with initial gyration radius of
  free ring polymer
* include minimization of the potential and hessian computation
* switch on langevin fluctuation/relaxation for given atoms during the 
  dynamical run

### Necessary fixes
* normal termination of the MPI execution in case of error
* for a MPI run, run each SIESTA calculation in a different directory
* allow more flexibility in SIESTA DFT input

### Code tidying up
* Collect dictionaries for atomic number, atomic weights and atomic labels 
  in a single module
* logging in potential setup subroutines