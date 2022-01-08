## Numerical integration

This page discusses numerical integration.
We want to solve a scalar equation (or a set of PDEs) in the form:

<img src="imgs/eq_PDE_vector_form.svg" width="200">

Where U is the vector of state variables, and Fx, Fy are the space (convective) fluxes.
In the finite-volume framework, we actually use the **integral form** of such equation, and denote by 
Uij the average value of the solution U in the cell "i,j".
The fluxes are to be evaluated at the North, South, East and West cell interfaces (subscripts N,S,E,W).

The numerical evaluation of fluxes can be done with a number of different schemes.
Hyper2D mostly implements the HLL or the Rusanov methods.

The time derivative can be discretized in different ways.
In case of the explicit Forward Euler method, and for a Cartesian grid, the solution at time step "n+1" is obtained as follows:

<img src="imgs/eq_discretized_Cartesian.svg" width="560">

For an unstructured grid, the expression is slightly different.
First of all, we have one single index "i".
In the equation, Ai is the cell area.
One needs to sum over all cell interfaces, compute the normal flux, multiply it by the interface length Lk and sum all these contributions.

<img src="imgs/eq_discretized_unstructured.svg" width="480">

Other time integration methods are possible.
Among the Hyper2D implementations, you may also find a midpoint Euler method, some point-implicit schemes and some Runge-Kutta 3 schemes.

Notice that, when you are computing the solution at the next time step, it is important that you do not overwrite the solution at the present timestep, **until you have finished your step**. 
Otherwise, you may mess up the fluxes computation. 
In Hyper2D, we mostly employ a temporary matrix U_new, and the solution is saved back into the matrix U at the end of the time step.