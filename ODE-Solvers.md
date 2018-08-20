Original Fortran sources from [www.unige.ch/~hairer](https://www.unige.ch/~hairer/software.html) converted to C# (using f2c).

All solvers support adaptive step size selection and dense output:

* `DOPRI5` explicit Runge-Kutta method of order 5(4) for problems `y'=f(x,y)`; with dense output of order 4
* `DOP853` explicit Runge-Kutta method of order 8(5,3) for problems `y'=f(x,y)`; with dense output of order 7
* `RODAS` Rosenbrock method of order 4(3), for problems of the form `My'=f(x,y)`; with dense output