### General approach

All contributions here are primarily targeted at sparse matrix operations. There are a couple of methods in Math.NET that are just not optimized for sparse storage, so the extension methods presented here should fill the gap (hopefully, optimized versions will be included in Math.NET over time).

Besides CPU performance, Math.NET is also lacking some control over memory allocations. The extension methods will, for example, allow you to create the transpose of a sparse matrix, copying it to an already allocated matrix, or making a matrix upper or lower triangular _in-place_. You can compute the residual `b - A*x` without allocating any temporary verctor storage, using the `matrix.Multiply(double alpha, Vector x, double beta, Vector y)` method, or compute the transpose matrix vector product without actually computing (thus allocating memory for) the transposed matrix.

### Extension methods

IMPORTANT: at the moment, most extensions are available for `Double` and `Complex` types only.

For a list of available extension methods, see the benchmarks section below. Most methods will be prefixed `Fast` (for example `FastKroneckerProduct`), so it's easy to find them.

### New features

* CoordinateStorage: like `CreateMatrix.SparseOfIndexed()`, just ... better.
* Sparse matrix generator (`CreateSparse` class): `Eye`, `Random`, `RandomSymmetric`, `Laplacian`, `Wathen`

### Iterative solvers

* Preconditioned CG
* SSOR preconditioner (preconditioning of PCG solver)
* _Planned_: SymmLQ, MinRes, GMRes, faster ML(n)BiCGStab and more ...

### Benchmark

|      Method      | Math.NET | Extension |     |
| ---------------- |---------:| ---------:| --- |
|           Multiply (Vector) |  756 ms |  200 ms | +     |
| Transpose Multiply (Vector) | 1308 ms |    1 ms | +++++ |
|                         Add |  403 ms |  122 ms | +     |
|           Kronecker Product | 1918 ms |    3 ms | ++++  |
|              Lower Triangle | 3070 ms |   30 ms | +++   |
|              Upper Triangle | 1770 ms |   13 ms | +++   |
|                     Get Row |  411 ms |    3 ms | +++   |
|                Extract Rows |  424 ms |    4 ms | +++   |
|             Extract Columns |  538 ms |  110 ms | +     |
|                Replace Rows | 2018 ms |   27 ms | ++    |
|                Permute Rows |  846 ms |    4 ms | +++   |
|             Permute Columns | 1101 ms |    3 ms | +++   |
|                   Row Norms |  313 ms |   12 ms | ++    |
|                Column Norms |   81 ms |   13 ms | +     |
|                  Scale Rows |  365 ms |    4 ms | ++    |
|               Scale Columns |  303 ms |    6 ms | ++    |
|              Normalize Rows |  234 ms |   10 ms | ++    |
|           Normalize Columns |  149 ms |   17 ms | +     |
|       Add Diagonal (Matrix) | 3600 ms |   11 ms | +++   |

Environment:
```
OS = Microsoft Windows NT 6.1.7601 Service Pack 1
Processor = AMD Phenom(tm) II X2 550 Processor, ProcessorCount = 2
CLR = MS.NET 4.0.30319.42000 (32-bit RELEASE)
```