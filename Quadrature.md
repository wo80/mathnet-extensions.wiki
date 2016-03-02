## MathNet.Numerics.Integration extensions

### New features

Adaptive quadrature: AdaptiveMixedDasDash

```
Application of Mixed Quadrature Rules in the Adaptive Quadrature Routine 
Debasish Das, Rajani B. Dash 

Gen. Math. Notes, Vol. 18, No. 1, September, 2013, pp. 46-63 
ISSN 2219-7184; Copyright © ICSRS Publication, 2013
```

Available online at http://www.geman.in

### Benchmark

Results for Engels set of test functions (target error `1e-8`):

```
OS = Microsoft Windows NT 6.1.7601 Service Pack 1
Processor = AMD Phenom(tm) II X2 550 Processor, ProcessorCount = 2
CLR = MS.NET 4.0.30319.42000 (32-bit RELEASE)
```

|      Method      | Time| Function evaluations |
| ---------------- |----:| --------------------:|
|       Adaptive Trapezium | 1967 ms |  15477862 |
|  Adaptive Mixed Das-Dash |   46 ms |     67582 |
