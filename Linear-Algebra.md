# MathNet.Numerics.LinearAlgebra extensions

IMPORTANT: most of the extensions are restricted to `Double` and `Complex` types.

### Extension methods

For a list of available extension methods, see the benchmarks section below.

### New features

### Benchmark
Extensions to the Math.NET Numerics software package.

| Tables                      |      |     |       |
| --------------------------- |-----:| ---:| ----- |
|           Multiply (Vector) | 1517 | 438 | +     |
| Transpose Multiply (Vector) | 2569 |   4 | ++++  |
|                         Add |  784 | 242 | +     |
|                    Multiply |  805 | 710 |       |
|           Kronecker Product | 4879 |  20 | +++   |
|                   Transpose |   85 |  73 |       |
|              Lower Triangle | 2358 |  54 | ++    |
|              Upper Triangle | 1351 |  14 | ++    |
|                 Extract Row |  817 |   5 | +++   |
|                Extract Rows |  858 |   6 | +++   |
|                Permute Rows | 2595 |   3 | ++++  |
|             Permute Columns | 3342 |   2 | +++++ |
|                  Clear Rows |   63 |  74 |       |
|               Clear Columns |   71 |  77 |       |
|                   Row Norms |  140 |  24 | +     |
|                Column Norms |  180 |  37 | +     |
|                  Scale Rows |  266 |  12 | ++    |
|               Scale Columns |  331 |  17 | ++    |
|              Normalize Rows |  334 |  25 | ++    |
|           Normalize Columns |  321 |  38 | +     |
|       Add Diagonal (Matrix) | 6576 |  23 | +++   |