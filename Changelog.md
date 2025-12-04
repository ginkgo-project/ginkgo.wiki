# Changelog

This file only contains the currently unreleased functionality. For the complete Changelog of currently released functionality, please visit our [CHANGELOG.md](https://github.com/ginkgo-project/ginkgo/blob/master/CHANGELOG.md) instead.

## Unreleased

### Version support changes

### Interface changes

### Behavior changes

+ Remove the dummy git hook that was installed by default to prevent unformatted commits [#1873](https://github.com/ginkgo-project/ginkgo/pull/1873)
+ Default collective communicator is a Dense communicator, rather than a neighborhood communicator [#1949](https://github.com/ginkgo-project/ginkgo/pull/1949)

### Deprecations

### Summary of previous deprecations

+ The `experimental::EnableDistributedLinOp` has been removed, `EnableLinOp` can be used instead [#1751](https://github.com/ginkgo-project/ginkgo/pull/1751).
+ The `Executor::run` overload without a name as first parameter has been deprecated [#1667](https://github.com/ginkgo-project/ginkgo/pull/1667)
+ The `device_reset` parameter of CUDA and HIP executors no longer has an effect, and its `allocation_mode` parameters have been deprecated in favor of the `Allocator` interface.
+ The CMake parameter `GINKGO_BUILD_DPCPP` has been deprecated in favor of `GINKGO_BUILD_SYCL`.
+ The `gko::reorder::Rcm` interface has been deprecated in favor of `gko::experimental::reorder::Rcm` based on `Permutation`.
+ The Permutation class' `permute_mask` functionality.
+ Multiple functions with typos (`set_complex_subpsace()`, range functions such as `conj_operaton` etc).
+ `gko::lend()` is not necessary anymore.
+ The classes `RelativeResidualNorm` and `AbsoluteResidualNorm` are deprecated in favor of `ResidualNorm`.
+ The class `AmgxPgm` is deprecated in favor of `Pgm`.
+ Default constructors for the CSR `load_balance` and `automatical` strategies
+ The PolymorphicObject's move-semantic `copy_from` variant
+ The templated `SolverBase` class.
+ The class `MachineTopology` is deprecated in favor of `machine_topology`.
+ Logger constructors and create functions with the `executor` parameter.
+ The virtual, protected, Dense functions `compute_norm1_impl`, `add_scaled_impl`, etc.
+ Logger events for solvers and criterion without the additional `implicit_tau_sq` parameter.
+ The global `gko::solver::default_krylov_dim`, use instead `gko::solver::gmres_default_krylov_dim`.
+ `array::get_num_elems()` has been renamed to `get_size()`
+ `matrix_data::ensure_row_major_order()` has been renamed to `sort_row_major()`
+ `device_matrix_data::get_num_elems()` has been renamed to `get_num_stored_elements()`
+ The CMake parameter `GINKGO_COMPILER_FLAGS` has been superseded by `CMAKE_CXX_FLAGS`, and `GINKGO_CUDA_COMPILER_FLAGS` has been superseded by `CMAKE_CUDA_FLAGS`
+ The `std::initializer_list` overloads of matrix `create` methods and constructors are deprecated in favor of explicit `array` parameters

### Added features
+ The distributed Vector supports creating a sub-vector [#1894](https://github.com/ginkgo-project/ginkgo/pull/1894)
+ Benchmark can test solver without reinitialization [#1881](https://github.com/ginkgo-project/ginkgo/pull/1881), [#1916](https://github.com/ginkgo-project/ginkgo/pull/1916)
+ New sparse matrix-matrix multiplication and addition interfaces, including ones that support value updates without structural changes [#1934](https://github.com/ginkgo-project/ginkgo/pull/1934)

### Improvements
+ Check the config validity [#1792](https://github.com/ginkgo-project/ginkgo/pull/1792)
+ Allow `gko::write` for LinOp [#1937](https://github.com/ginkgo-project/ginkgo/pull/1937)
+ Improve config error message [#1944](https://github.com/ginkgo-project/ginkgo/pull/1944)
+ Improve Coo as non local matrix in distributed matrix [#1883](https://github.com/ginkgo-project/ginkgo/pull/1883)
+ Added more options to the BLAS and solver benchmarks [#1884](https://github.com/ginkgo-project/ginkgo/pull/1884)
+ Merged dot products in the PIPECG algorithm [#1908](https://github.com/ginkgo-project/ginkgo/pull/1908)
+ Allow specifying stopping criterion parameters with arguments involving narrowing conversions, so that builds are no longer failing with iteration counts of type `int` [#1941](https://github.com/ginkgo-project/ginkgo/pull/1941)
+ Improved error messages with unsupported ValueType or IndexType [#1945](https://github.com/ginkgo-project/ginkgo/pull/1945)
+ Improve distributed SpMV performance by submitting next local kernel before waiting for row gatherer [#1882](https://github.com/ginkgo-project/ginkgo/pull/1882)
+ Support ARM, ROCm 7, and CUDA 13 with CI validation [#1954](https://github.com/ginkgo-project/ginkgo/pull/1954)
+ Improve the apply log message in profiler hook [#1921](https://github.com/ginkgo-project/ginkgo/pull/1921)

### Fixes
+ Fix an error when running with MPICH-based MPI implementations [#1875](https://github.com/ginkgo-project/ginkgo/pull/1875)
+ Fix the inverse iteration example [#1878](https://github.com/ginkgo-project/ginkgo/pull/1878)
+ Fix ginkgo CMake `try_compile` variable used by the other project with newer CMake [#1895](https://github.com/ginkgo-project/ginkgo/pull/1895)
+ Fix typename issue from MSVC with CUDA [#1904](https://github.com/ginkgo-project/ginkgo/pull/1904)
+ Fix strict alias issue [#1903](https://github.com/ginkgo-project/ginkgo/pull/1903)
+ Fix MSVC with Intel MPI [#1906](https://github.com/ginkgo-project/ginkgo/pull/1906)
+ Handle unsupported cuda architectures in function properly [#1853](https://github.com/ginkgo-project/ginkgo/pull/1853)
+ Fix a bug in the matrix assembly for GPU-aware MPI [#1887](https://github.com/ginkgo-project/ginkgo/pull/1887)
+ Fix clang 16 `dynamic_cast` to final class [#1924](https://github.com/ginkgo-project/ginkgo/pull/1924)
+ Fix CUDA 13 building issue [#1926](https://github.com/ginkgo-project/ginkgo/pull/1926)
+ Fix bug in ParILUT threshold select for larger matrices on GPUs [#1877](https://github.com/ginkgo-project/ginkgo/pull/1877)
+ Fix type names of the Kokkos SYCL executor and memory spaces [#1940](https://github.com/ginkgo-project/ginkgo/pull/1940)
+ Fix sanitization of numeric values in matrix statistics benchmark [#1950](https://github.com/ginkgo-project/ginkgo/pull/1950)
