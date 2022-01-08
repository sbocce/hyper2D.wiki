### Implementing your own PDEs

If you want to implement your own PDEs, **the simplest thing is picking an existing pde.f03 file and modify it according to your needs.**
This page discusses the implementation of the Euler equations for gas dynamics, since they are so common.
The equations compose a system of 4 PDEs for the density, x-momentum, y-momentum and the total energy:

<img src="imgs/euler_eqs.svg">

The terms appeared derived wrt to time are here referred as the "conserved solution" U, and the x and y fluxes are Fx and Fy.
In the whole domain, U has size U(4, Nx, Ny).
For instance, U(1,i,j) is the density for the cell (i,j), U(2,i,j) is the ux velocity in cell (i,j) etc.
In the pde.f03 module, we mostly have functions that take as an input the solution **in a single cell**, or U_ij.

Now, the pde.f03 file is a module.
You will need to load the "global_module" module, that contains a bunch of variables such as the number of elements along x and y, the domain size etc.
Then, you can declare some variables that will be seen in the whole module.
Hyper2D requires that you specify the number of equations to be solved (in our case, 4 equations).
Also, you need to assign a name for the primitive variables, and write it in the "prim_names" array.
This is not important for the simulation itself, but these names are used by the "tools" module, when saving the solution to the VTK format.

In the Euler equations, we need to use the adiabatic constant Gamma, so we define its value here as a constant.
If you don't want gamma to be a constant, you can code a subroutine that computes it, of course (see the hyper2D_hypersonic examples).

```Fortran
module pde

  use global_module

  implicit none

  ! Specify info about the system
  integer, parameter :: Neq = 4 ! Number of equations
  
  character(len=20), dimension(Neq) :: prim_names = (/'rho','UUx','UUy','PPP'/)

  real,    parameter :: gam = 1.66667  ! Adiabatic constant 

  contains

  [...]
```

Now we start specifying functions that contain the actual PDE info.
We need at least the following subroutines:

- initialize_solutions()

- assign_BCs()

- compute_primitive_from_conserved()

- compute_conserved_from_primitive()

- compute_flux_ws_x()

- compute_flux_ws_y()

- compute_source_term()

This completely specifies a pde.f03 file.
You can create additional subroutines of course, that you call inside these functions.

Ok, let us start by a function to initialize the solution inside the domain.
Hyper2D calls this very early, before starting the time integration.
In the following, we initialize the background density and pressure 
to 1, background velocity to zero, and then introduce a jet from the 
left boundary, with density and pressure 1, and velocity of 0.5 m/s.

```Fortran

  subroutine initialize_solution(U)

    implicit none

    real(kind=8), dimension(:,:), intent(inout) :: U

    integer      :: i, i_start, i_stop, j_start, j_stop
    real(kind=8) :: rho0, ux0, uy0, P0

    ! Initialize all cells (background)
    rho0 = 1.0
    ux0  = 0.0
    uy0  = 0.0
    P0   = 1.0

    U(1,:,:) = rho0     ! Density
    U(2,:,:) = rho0*ux0 ! Momentum along x
    U(3,:,:) = rho0*uy0 ! Momentum along y
    U(4,:,:) = rho0*(ux0*ux0 + uy0*uy0)/2.0 + P0/(gam-1.0) ! total energy

    ! Introduce a jet
    rho0 = 1.0
    ux0  = 0.5
    uy0  = 0.0
    P0   = 1.0

    ! Jet position
    i_start = 1 ! First cell is a ghost cell
    i_stop  = round(real(Nx)/10.0) ! Finish at 1/10 of the domain
    
    j_start = round(real(Ny)/2) - round(real(Ny)/10.0)
    j_stop  = round(real(Ny)/2) + round(real(Ny)/10.0)
    
    U(1, i_start:i_stop, j_start:j_stop) = rho0     ! Density
    U(2, i_start:i_stop, j_start:j_stop) = rho0*ux0 ! Momentum along x
    U(3, i_start:i_stop, j_start:j_stop) = rho0*uy0 ! Momentum along y
    U(4, i_start:i_stop, j_start:j_stop) = rho0*(ux0*ux0 + uy0*uy0)/2.0 + P0/(gam-1.0) ! total energy

  end subroutine
```

Then, we need a function to assign boundary conditions (BCs).
This function will assign a value to the layers of ghost cells.
In this case, we have already assigned a value to the ghost cells through the initialization, and since we want this value to stay constant, we will do nothing at the left boundary.
At the right boundary, we want the jet to flow freely out of the domain, so we will
impose a condition of zero gradient.

Notice that you can tweak Hyper2D to have whatever number of ghost cell layers (more ghost cells allow to reach higher order in space), we assume that you have 2 layers here.
Hyper2D will call this function before each integration step, so that BCs can be updated dynamically.

```Fortran
  subroutine assign_BCs(U)

    implicit none

    real(kind=8), dimension(:,:,:), intent(inout) :: U

    integer :: i, j

    ! ----- Do nothing at the left boundary

    ! ----- Zero gradient at the right boundary
    if (i .eq. Nx-1) then
      U(:,i,j) = U(:,Nx-2,j) ! Copy the solution in the previous cell
    else if (i .eq. Nx) then ! Last ghost cell
      U(:,i,j) = U(:,Nx-2,j) ! Copy the solution in the last physical cell
    end if

    ! ---- Zero gradient on bottom boundary
    if (j .eq. 1) then
      U(:,i,j) = U(:,i,3)    ! Copy the solution in the third cell
    else if (j .eq. 2) then  ! Second ghost cell
      U(:,i,j) = U(:,i,3)    ! Copy the solution in the first physical cell
    end if

    ! ---- Zero gradient on top boundary
    if (j .eq. Ny) then
      U(:,i,j) = U(:,i,Ny-2)    ! Copy the solution in the previous cell
    else if (j .eq. Ny-1) then  ! Second last ghost cell
      U(:,i,j) = U(:,i,Ny-2)    ! Copy the solution in the first physical cell
    end if

  end subroutine
```

At this point we are ready to implement the actual system of PDEs.
First, let's provide functions to compute primitive variables (density, velocity, pressure) from conserved variables (density, momentum, total energy).
The function takes the solution in a single cell as an input and returns a primitive
variables array.
This function is needed for computing the fluxes and for writing out the solution.

```Fortran
  subroutine compute_primitive_from_conserved(U, prim)

    implicit none

    real(kind=8), dimension(Neq), intent(in)  :: U
    real(kind=8), dimension(Neq), intent(out) :: prim

    ! Working variables
    real(kind=8) :: rho, ux, uy, P

    ! Extract primitive variables
    rho = U(1)
    ux  = U(2)/(rho + 1.0d-25) ! Use a small tolerance, since rho may be zero
    uy  = U(3)/(rho + 1.0d-25) ! Use a small tolerance, since rho may be zero
    P   = (gam - 1.0)*( U(4) - rho*(ux*ux + uy*uy)/2.0 )

    ! Compose array of primitive variables
    prim(1) = rho
    prim(2) = ux
    prim(3) = uy
    prim(4) = P

  end subroutine
```

We can do the opposite as well, compuring conserved variables from primitive ones, 
although this may not be needed. You do need that if you want to use higher order accuracy, where you want to perform reconstruction on primitive variables and then move back to conserved ones.
If in doubt, implement it.

```Fortran
  subroutine compute_conserved_from_primitive(prim, U)

    implicit none

    real(kind=8), dimension(Neq), intent(in)  :: prim
    real(kind=8), dimension(Neq), intent(out) :: U

    ! Working variables
    real(kind=8) :: rho, ux, uy, P

    ! Extract primitive variables
    rho = prim(1)
    ux  = prim(2)
    uy  = prim(3)
    P   = prim(4)

    ! Compose array of primitive variables
    U(1) = rho
    U(2) = rho*ux
    U(3) = rho*uy
    U(4) = rho*(ux*ux + uy*uy)/2.0 + P/(gam - 1.0)

  end subroutine
```

Now we implement the fluxes. 
Let's start by fluxes along x.
For convenience, in Hyper2D we define the flux functions such that they also
return the wavespeeds.
This is useful for numerical flux functions.

```Fortran
  subroutine compute_flux_ws_x(U, Fx, ws_max, ws_min)

    implicit none

    real(kind=8), dimension(Neq), intent(in)  :: U
    real(kind=8), dimension(Neq), intent(out) :: Fx
    real(kind=8), intent(out) :: ws_max, ws_min

    real(kind=8), dimension(Neq) :: prim
    real(kind=8) :: rho, ux, uy, P, rhoE

    ! Compute primitive variables
    call compute_primitive_from_conserved(U, prim)
    rho = prim(1)
    ux  = prim(2)
    uy  = prim(3)
    P   = prim(4)

    rhoE = rho*(ux*ux + uy*uy)/2.0 + P/(gam-1)

    ! Assemble fluxes Fx
    Fx(1) = rho*ux
    Fx(2) = rho*ux*ux + P
    Fx(3) = rho*ux*uy
    Fx(4) = rhoE*ux + P*ux

    ! Maximum and minimum wave speeds (eigenvalues of the Euler system)
    ws_max = ux + sqrt(gam*P/rho)
    ws_min = ux - sqrt(gam*P/rho)

  end subroutine
```

You can do the very same thing for the y-fluxes (pay attention to the subscripts
in the equations):

```Fortran
  subroutine compute_flux_ws_y(U, Fy, ws_max, ws_min)

    implicit none

    [...]

    ! Maximum and minimum wave speeds (eigenvalues of the Euler system)
    ws_max = uy + sqrt(gam*P/rho)
    ws_min = uy - sqrt(gam*P/rho)

  end subroutine
```

Finally, we may need a function that computes the source terms.
You may not need this function: 
it depends on the implementation of the time integrator.
Just check if an existing pde.f03 file has it and act accordingly.
We refer to the axisymmetric cases for an example of the source term implementation.


