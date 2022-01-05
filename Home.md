### Welcome!
Hyper2D is a minimalistic finite-volume solver for hyperbolic equations and hypersonic flows.

By **minimalistic**, we mean that Hyper2D is **simple**. 
As simple as we could make it. And you will like it.
No object-oriented programming, no latest programming language functionalities, just good old Fortran 2003.
Simple structure, simple code, quick learning!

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

In order to keep the software as simple as possible, we provide different implementations of the solver:

* 1D, to familiarize with the code, written in Octave/MATLAB and in Fortran. These versions include simple first order numerical schemes (directories "PDE1D_Octave" and "src_hyper1D_simple"), but also a more advanced program showing higher order formulations in time and space ("src_hyper1D").

### Structure of the code
