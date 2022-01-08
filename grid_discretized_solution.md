## Grid and discretized solution

Hyper2D comes in different versions. 
Most of them employ a Cartesian grid, but an unstructured version is also provided.

### Cartesian grid

In the Cartesian grid versions of Hyper2D the solution is stored in a 3D matrix U(Neq, i, j). 
The first entry, Neq, is the number of equations. 
For instance, for a single scalar PDE, this would be Neq = 1. 
For the 2D Euler equations we have the density, momentum along x and y and energy; this gives 4 equations and
Neq = 4.
The second and third indices identify the cell on the 2D domain.

![Figure: solution matrix](imgs/scheme_grid.png)

<img src="imgs/scheme_grid.png" width=50%>

Boundary conditions are imposed in Hyper2D by using some layers of ghost cells for each side.
Employing more layers of ghost cells allows to obtain a high order space discretization at the boundaries.
In the figure, we show a Cartesian grid with two layers of ghost cells. 
The cells at the very corners are simply inactive.

![Figure: grid](imgs/grid_2D.svg)

### Unstructured grid of quads

A version of Hyper2D working on an **unstructured grid of quadrilaterals** is also available.
In such case, the solution is represented with a 2D matrix, U(Neq, i), where "i" is the 
cell index. 

One possibility for building the mesh is using gmsh and then exporting it in SU2 format. 
Some tools are provided for reading this mesh and converting it in the format readable by Hyper2D.
These tools will create the "mesh.hyp" and "nodes.hyp" files. 
You need to move these files in the "src" directory and you are ready to go.



