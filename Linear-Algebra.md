## MathNet.Numerics.LinearAlgebra extensions

IMPORTANT: at the moment, most extensions are available for `Double` and `Complex` types only.

### Extension methods

For a list of available extension methods, see the benchmarks section below. Most methods will be prefixed `Fast` (for example `FastKroneckerProduct`), so it's easy to distinguish them from Math.NETs methods and easy to find them in IntelliSense.

### New features

* CoordinateStorage: somewhat like Math.NET's `CreateMatrix.SparseOfIndexed(...)`.
* Preconditioned CG (iterative solver for symmetric problems)
* SSOR preconditioner (for preconditioning of symmetric problems, used with PCG)

### Benchmark

```
OS = Microsoft Windows NT 6.1.7601 Service Pack 1
Processor = AMD Phenom(tm) II X2 550 Processor, ProcessorCount = 2
CLR = MS.NET 4.0.30319.42000 (32-bit RELEASE)
```

|      Method      | Math.NET | Extension |     |
| ---------------- |---------:| ---------:| --- |
|           Multiply (Vector) | 1513 ms |  395 ms | +     |
| Transpose Multiply (Vector) | 1589 ms |    3 ms | ++++  |
|                         Add |  795 ms |  295 ms | +     |
|           Kronecker Product | 5991 ms |    6 ms | ++++  |
|              Lower Triangle | 6078 ms |   63 ms | ++    |
|              Upper Triangle | 3479 ms |   22 ms | +++   |
|                Extract Rows |  525 ms |    5 ms | +++   |
|                Permute Rows | 2495 ms |    4 ms | ++++  |
|             Permute Columns | 3306 ms |    4 ms | ++++  |
|                   Row Norms |  118 ms |   26 ms | +     |
|                Column Norms |  123 ms |   33 ms | +     |
|                  Scale Rows |  287 ms |    8 ms | ++    |
|               Scale Columns |  338 ms |   16 ms | ++    |
|              Normalize Rows |  262 ms |   29 ms | +     |
|           Normalize Columns |  287 ms |   37 ms | +     |
|       Add Diagonal (Matrix) | 5296 ms |   15 ms | +++   |
