## Welcome to the Hyper2D wiki!

Hyper2D, a minimalistic finite-volume solver for hyperbolic equations and hypersonic flows.

![Image: simulations with hyper2D](imgs/hyper2d_images.png)

### Table of Contents  
[What is Hyper2D?](#what-is)  

[Citing Hyper2D](#citing)

[License](#licensing)

[Capabilities](#capabilities)

[Grid and discretized solution](#discretized-solution)

[Structure of the code](#structure-code)

[Implementing your PDEs](#implementing-pdes)

[Output](#output)

<a name="what-is"/>

### What is Hyper2D?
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

<a name="citing"/>

### Citing Hyper2D in your work

If you publish results obtained with Hyper2D, please cite:

---

[WORK IN PROGRESS] Boccelli S., McDonald J. G., Magin T. E., _Hyper2D: a minimalistic finite-volume solver for hyperbolic equations and hypersonic flows_, ........ WORK IN PROGRESS

---

<a name="licensing"/>

### Licensing

Hyper2D is released under the BSD-3-clause license.

<a name="capabilities"/>

### Capabilities

In order to keep the software as simple as possible, we provide different implementations of the solver, that you can find in different directories:

1. The **hyper1D** directory contains 1D solvers, written in Octave/MATLAB and in Fortran. 
  These are mostly aimed at familiarizing with the code and employ simple first order numerical schemes (directories "PDE1D_Octave" and "src_hyper1D_simple").
  A more advanced program showing higher order formulations in time and space is given in the sub-directory "src_hyper1D".

2. The **hyper2D_single_core** directory contains a number of possibilities:
 * "hyper2D_basic" contains the simplest implementation and mostly extends hyper1D to two dimensions; Higher order (in space and time)
    methods are also given into sub-directories.
 * "hyper2D_flatplate" shows how to introduce solid boundaries into the domain.
 * "hyper2D_hypersonic" is aimed at solving the compressible Euler equations of gas dynamics including non-perfect gas thermodynamics 
    (including a two-temperature roto-translational/vibrational model).
 * "hyper2D_kinetic" solves the 1D1V Boltzmann/Vlasov kinetic equation in phase space. One axis represents physical space, and the other 
    axis represents the particle velocity.

3. The **hyper2D_CUDA** directory gives a CUDA Fortran implementation. This usually gives some pretty large speed-up 
   (depending on your hardware of course).
   In the directory, you will find a basic implementation as well as a mode sophisticated one, including 3rd-order time integration
   with a low-storage TVD Runge-Kutta method and higher order space integration with either MUSCL or WENO methods (up to 5th-order).

<a name="discretized-solution"/>

### Grid and discretized solution

As mentioned, Hyper2D supports mostly Cartesian grids, but also has some unstructured implementations.
For the Cartesian implementations, the solution is a 3D matrix U(Neq,i,j), where Neq is the number of equations
of your system of PDEs, and i,j are the indices identifying the cell.
To extract the solution in the single cell "i,j", you call: U_cell = U(:,i,j).

In the unstructured implementation, a single index "i" is used for the cells, and the solution is a 2D matrix U(Neq,i).

More details are given in this page: 
[Grid and discretized solution](grid_discretized_solution)


<a name="structure-code" />

### Structure of the code

In this page, you can find more info about the [structure of the code](structure_of_the_code).


<a name="implementing-pdes"/>

### Implementing your own PDEs

Hyper2D comes with some hyperbolic PDEs already implemented.
Mostly, you will find the shallow water equations and various flavours of the compressible Euler equations (classical, 
relativistic and axisymmetric).
Implementing new (scalar or systems of) PDEs is just a matter of copying an existing "pde" file and modifying it.

Basically, you will need to specify the number of equations (e.g. 1 for a scalar equation) the flux functions, how to convert
conserved variables to primitive variables (and vice-versa), and the expression for source terms (often equal to zero).

For a more indepth guide, see: [Implementing your own PDEs](implement_pde)


<a name="numerical-integration"/>

### Numerical integration

Hyper2D implements some different numerical integration schemes.
Most time integrators are explicit in time



<a name="output"/>

### Output

The output will be in VTK file format for hyper2D and hyper2D_CUDA, and will be a simple dat file for the 1D implementations.
