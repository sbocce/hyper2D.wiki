### Welcome!
Hyper2D is a minimalistic finite-volume solver for hyperbolic equations and hypersonic flows.

By **minimalistic**, we mean that Hyper2D is **simple**. 
As simple as we could make it. And you will like it.
Mostly (but not only) Cartesian grids.
No object-oriented programming, no latest programming language functionalities, just good old Fortran 2003.
Simple structure, simple grids, simple code, quick learning!
Single core **OR** GPU parallelization with CUDA Fortran.

* Are you a **newcomer to the finite-volume method** and want to learn it?
* Do you want to run some good-looking fluid dynamic simulations?
* Or, are you a researcher implementing **your own set of hyperbolic PDEs**?

Then Hyper2D may be the code for you. 
Check out some simulations!

![Image: simulations with hyper2D](imgs/hyper2d_images.png)

### Citing Hyper2D in your work

If you publish results obtained with Hyper2D, please cite:

---

[SUBMITTED] Boccelli S., McDonald J. G., Magin T. E., _Hyper2D: a minimalistic finite-volume solver for hyperbolic equations and hypersonic flows_, SoftwareX.

---

### Licensing

Hyper2D is released under the BSD-3-clause license.

### Capabilities

In order to keep the software as simple as possible, we provide different implementations of the solver, that you can find in different directories:

1. The **hyper1D** directory contains 1D solvers, written in Octave/MATLAB and in Fortran. 
  These are mostly aimed at familiarizing with the code and employ simple first order numerical schemes (directories "PDE1D_Octave" and "src_hyper1D_simple").
  A more advanced program showing higher order formulations in time and space is given in the sub-directory "src_hyper1D".

2. The **hyper2D_single_core** directory contains a number of possibilities:
 * "hyper2D_basic" contains the simplest implementation and mostly extends hyper1D to two dimensions; Higher order (in space and time)
    methods are also given into sub-directories.
 * "hyper2D_flatplate" shows how to introduce solid boundaries into the domain.
 * "hyper2D_hypersonic" is aimed at 

### Implementing your own PDEs

Hyper2D comes with some hyperbolic PDEs already implemented.
Mostly, you will find the shallow water equations and various flavours of the compressible Euler equations (classical, 
relativistic and axisymmetric).
Implementing new (scalar or systems of) PDEs is just a matter of copying an existing "pde" file and modifying it.

Basically, you will need to specify the number of equations (e.g. 1 for a scalar equation) the flux functions, how to convert
conserved variables to primitive variables (and vice-versa), and the expression for source terms (often equal to zero).

### Output

The output will be in VTK file format for hyper2D and hyper2D_CUDA, and will be a simple dat file for the 1D implementations.
