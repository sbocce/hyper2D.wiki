## Implementing your own PDEs

If you want to implement your own PDEs, the simplest thing is picking an existing pde.f03 file and modify it according to your needs.
This page discusses the implementation of the Euler equations for gas dynamics, since they are so common.
The equations compose a system of 4 PDEs for the density, x-momentum, y-momentum and the total energy:



First, the pde.f03 file is a module.
In the header, you can define some 


```Fortran
s = "Fortran syntax"
print s
```

