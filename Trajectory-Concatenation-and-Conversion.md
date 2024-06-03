# Trajectory Concatenation and Conversion
## Trajectory Concatentation
Each simulation was ran in 1 ns increments for 100 ns in total. To join each nanosecond in the correct order, the following command was run using  `gmx trjcat` in GROMACS:

For surface-free simulations:  
`gmx_mpi trjcat -f step5_*.xtc -o traj_100ns.xtc -settime -tu ns`

For surface simulations:  
`gmx_mpi trjcat -f step7_*.trr -o traj_100ns.xtc -settime -tu ns`

Each trajectory file was assigned the appropriate start time (i.e., step5_1.xtc - 0 ns, step5_2.xtc - 1 ns, etc.). The base trajectory file for the entire simulation is `traj_100ns.xtc`.

***

## Trajectory Conversion
For visualization purposes, the absolute coordinates of atoms was shifted to center the enzyme within the simulation box by using `gmx trjconv` in GROMACS:

For surface-free simulations:  
`gmx_mpi trjconv -s step4.0_minimization.tpr -f traj_100ns.xtc -o traj_100ns_noPBC.xtc -pbc mol -center`  
(Select 1-Protein for centering and 0-System for output)

For surface simulations:  
`gmx_mpi trjconv -s step6.0_minimization.tpr -f traj_100ns.xtc -o traj_100ns_noPBC.xtc -pbc mol -center`  
(Select 1-Protein for centering and 0-System for output)  

The resultant trajectory file (`traj_100ns_noPBC.xtc`) has the enzyme in the center of the simulation box while keeping all molecules whole across the periodic boundaries. To place all atoms within the simulation box again, another use of `gmx trjconv` was implemented:

For surface-free simulations:  
`gmx_mpi trjconv -s step4.0_minimization.tpr -f traj_100ns_noPBC.xtc -o traj_100ns_atom.xtc -pbc atom`  

For surface simulations:  
`gmx_mpi trjconv -s step6.0_minimization.tpr -f traj_100ns_noPBC.xtc -o traj_100ns_atom.xtc -pbc atom`  

This produced the final trajectory file (`traj_100ns_atom.xtc`) for whole-system trajectory visualization.