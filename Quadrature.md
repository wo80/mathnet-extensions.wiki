### New features

Adaptive quadrature:

* `AdaptiveGaussLobatto` integrator:
W. Gander and W. Gautschi, _Adaptive Quadrature - Revisited_,
BIT Vol. 40, No. 1, March 2000, pp. 84-101.
Available online at https://www.inf.ethz.ch/personal/gander/

* `AdaptiveMixedDasDash` integrator:
Debasish Das, Rajani B. Dash, _Application of Mixed Quadrature Rules in the Adaptive Quadrature Routine_, 
Gen. Math. Notes, Vol. 18, No. 1, September, 2013, pp. 46-63.
Available online at http://www.geman.in

### Benchmark

Results for Engels set of test functions (target error `1e-8`):

|      Method      | Time| Function evaluations |
| ---------------- |----:| --------------------:|
|       Adaptive Trapezium | 1967 ms |  15477862 |
|   Adaptive Gauss-Lobatto |   47 ms |    119820 |
|  Adaptive Mixed Das-Dash |   67 ms |     67582 |

Environment:
```
OS = Microsoft Windows NT 6.1.7601 Service Pack 1
Processor = AMD Phenom(tm) II X2 550 Processor, ProcessorCount = 2
CLR = MS.NET 4.0.30319.42000 (32-bit RELEASE)
```