### General approach

All contributions here are primarily targeted at sparse matrix operations. There are a couple of methods in Math.NET that are just not optimized for sparse storage, so the extension methods presented here should fill the gap (hopefully, optimized versions will be included in Math.NET over time).

Besides CPU performance, Math.NET is also lacking some control over memory allocations. The extension methods will, for example, allow you to create the transpose of a sparse matrix, copying it to an already allocated matrix, or making a matrix upper or lower triangular _in-place_. You can compute the residual `b - A*x` without allocating any temporary vector storage, using the appropriate `matrix.Multiply` method, or compute the transpose matrix vector product without actually computing (thus allocating memory for) the transposed matrix.

### Extension methods

_IMPORTANT_: at the moment, extensions are available for `Double` and `Complex` types only.

For a list of available extension methods, see the benchmarks section below. Most methods will be prefixed `Fast` (for example `FastKroneckerProduct`) to avoid naming conflicts (and make it easy to find them using IntelliSense). In general, the extension methods will be available for the specific type only, so if the extensions don't show up, make sure you are using the `SparseMatrix` type and not a parent type like `Matrix<double>`.

### New features

* CoordinateStorage: like `CreateMatrix.SparseOfIndexed()`, just ... better.
* Sparse matrix generator `CreateSparse`: `Zeros`, `Eye`, `Random`, `RandomSymmetric`, `Laplacian`, `Wathen`

### Iterative solvers

* Preconditioned CG
* SSOR preconditioner (preconditioning of PCG solver)
* _Planned_: SymmLQ, MinRes, GMRes, faster ML(n)BiCGStab and more ...

### Benchmark

|      Method                 | Math.NET | Extension |     |
| --------------------------- |---------:| ---------:| --- |
|           Multiply (Vector) |   227 ms |     54 ms | +   |
| Transpose Multiply (Vector) |     4 ms |      1 ms | +   |
|                         Add |   116 ms |     33 ms | +   |
|           Kronecker Product |   390 ms |      3 ms | +++ |
|              Lower Triangle |   700 ms |     21 ms | ++  |
|              Upper Triangle |   393 ms |     27 ms | ++  |
|                     Get Row |   128 ms |      2 ms | ++  |
|                Extract Rows |    15 ms |      2 ms | +   |
|             Extract Columns |   159 ms |     75 ms | +   |
|                Replace Rows |   351 ms |      5 ms | ++  |
|                Permute Rows |   195 ms |      1 ms | +++ |
|             Permute Columns |   244 ms |      1 ms | +++ |
|                   Row Norms |    23 ms |      6 ms | +   |
|                Column Norms |    22 ms |      6 ms | +   |
|                  Scale Rows |    38 ms |      2 ms | ++  |
|               Scale Columns |    48 ms |      2 ms | ++  |
|              Normalize Rows |    44 ms |      4 ms | ++  |
|           Normalize Columns |    65 ms |      6 ms | ++  |
|       Add Diagonal (Matrix) |  1069 ms |      5 ms | +++ |

Math.NET Numerics 4.15.0, Environment:
```
OS=Microsoft Windows NT 10.0.19042.0
Processor=AMD Ryzen 5 3600 6-Core Processor, ProcessorCount=12
CLR=MS.NET 6.0.0, Arch=64-bit RELEASE
```