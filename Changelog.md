# Changelog

This file only contains the currently unreleased functionality. For the complete Changelog of currently released functionality, please visit our [CHANGELOG.md](https://github.com/ginkgo-project/ginkgo/blob/master/CHANGELOG.md) instead.

## Unreleased

### Version support changes

+ After [#2003](https://github.com/ginkgo-project/ginkgo/pull/2003), Ginkgo supports ROCm from 4.5+ to 6.2.0+
+ After [#2023](https://github.com/ginkgo-project/ginkgo/pull/2023), Ginkgo supports oneAPI from 2024.1+

### Interface changes

+ No chain `LinOp::apply` anymore [#2001](https://github.com/ginkgo-project/ginkgo/pull/2001)
+ Template parameters other than a value type aren't allowed for `preconditioner::Ic` and `preconditioner::Ilu` [#1998](https://github.com/ginkgo-project/ginkgo/pull/1998)
+ The apply functions in `distributed::RowGatherer` take a `GenericDenseCache` as workspace argument [#1996](https://github.com/ginkgo-project/ginkgo/pull/1996)
+ `clone` is not longer under `PolymorphicObject`. it is moved to `Cloneable` and class can optionally inherit from `Cloneable` to support `clone`. [#2005](https://github.com/ginkgo-project/ginkgo/pull/2005)
+ Csr strategy uses enum csr::spmv_strategy now and the shared_ptr way on strategy_type is deprecated. [#2024](https://github.com/ginkgo-project/ginkgo/pull/2024)
+ No HWLOC usage in Ginkgo. `struct machine_topology (MachineTopology)`, `get_closest_pus()`,  and `get_closest_numa()` are removed [#2060](https://github.com/ginkgo-project/ginkgo/pull/2060)
+ Disable copy/move constructor/assignment for all polymorphic objects [#2136](https://github.com/ginkgo-project/ginkgo/pull/2136) [#2159](https://github.com/ginkgo-project/ginkgo/pull/2159) [#2163](https://github.com/ginkgo-project/ginkgo/pull/2163) 
+ `Criterion::check` returns a `stopping_indicators` struct with `all_converged` and `one_changed` instead of a `bool` and a `bool* one_changed` output parameter [#1897](https://github.com/ginkgo-project/ginkgo/pull/1897)
+ ParICT parameter `lt_strategy` is now called `lh_strategy` [#2219](https://github.com/ginkgo-project/ginkgo/pull/2219)
+ SYCL executor class `DpcppExecutor` is now called `SyclExectuor` [#2219](https://github.com/ginkgo-project/ginkgo/pull/2219)
+ Distributed `Partition` is now called `partition` and is no longer polymorphic [#2219](https://github.com/ginkgo-project/ginkgo/pull/2219)
+ `Sellp` no longer stores the slice lengths: `get_slice_lengths()` and `get_const_slice_lengths()` are removed, and the slice sets are `int64` instead of `size_type` [#2233](https://github.com/ginkgo-project/ginkgo/pull/2233)
+ All previously deprecated interfaces and CMake options are removed, see [Interface Change 2.0](https://github.com/ginkgo-project/ginkgo/blob/develop/INTERFACE_CHANGE.2.md) for the replacements [#2222](https://github.com/ginkgo-project/ginkgo/pull/2222)

### Behavior changes

### Deprecations
+ Distributed matrix functions, `get_local_matrix()` and `get_non_local_matrix()` have been deprecated, and the new functions are `get_diag_matrix()` and `get_off_diag_matrix()`. We hope that this reduces confusion on their behaviour. [#2017](https://github.com/ginkgo-project/ginkgo/pull/2017)
+ `std::make_shared<Csr<...>::<strategy_type>>...` has been deprecated, and the new functions are just enum `gko::matrix::csr::spmv_strategy::<strategy>`. [#2024](https://github.com/ginkgo-project/ginkgo/pull/2024)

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
+ Minimum iteration stopping criterion that avoids checking the provided inner stopping criteria for the first iterations [#1951](https://github.com/ginkgo-project/ginkgo/pull/1951)
+ Add lightweight view representation of Dense [#1978](https://github.com/ginkgo-project/ginkgo/pull/1978), Ell [#1991](https://github.com/ginkgo-project/ginkgo/pull/1991), Coo [#1992](https://github.com/ginkgo-project/ginkgo/pull/1992), Sellp [#1993](https://github.com/ginkgo-project/ginkgo/pull/1993), Hybrid [#2004](https://github.com/ginkgo-project/ginkgo/pull/2004), Csr [#2020](https://github.com/ginkgo-project/ginkgo/pull/2020) for kernels
+ Add a RowScatterer class, which enables scattering and accumulation at receiver. It is the inverse of the RowGatherer class [#1995](https://github.com/ginkgo-project/ginkgo/pull/1995)
+ Add support for cuDSS for use as a direct solver. [#1999](https://github.com/ginkgo-project/ginkgo/pull/1999)
+ Add support for triangular solvers with the DpcppExecutor [#2023](https://github.com/ginkgo-project/ginkgo/pull/2023)
+ Distributed Matrix can write owning matrices to mtx by assuming the col index map is the same as row's [#2053](https://github.com/ginkgo-project/ginkgo/pull/2053) 
+ Add a uniform coarsening algorithm [#2016](https://github.com/ginkgo-project/ginkgo/pull/2016)
+ Add PMIS coarsening algorithm with direct, classical and ext+i interpolation strategies [#2035](https://github.com/ginkgo-project/ginkgo/pull/2035), [#2037](https://github.com/ginkgo-project/ginkgo/pull/2037), [#2104](https://github.com/ginkgo-project/ginkgo/pull/2104), [#2185](https://github.com/ginkgo-project/ginkgo/pull/2185), [#2186](https://github.com/ginkgo-project/ginkgo/pull/2186), [#2188](https://github.com/ginkgo-project/ginkgo/pull/2188)
+ Add validation to matrix [#2081](https://github.com/ginkgo-project/ginkgo/pull/2081) and solver [#2082](https://github.com/ginkgo-project/ginkgo/pull/2082)
+ Add a restart ratio parameter for GMRES [#2073](https://github.com/ginkgo-project/ginkgo/pull/2073)
+ Add a distributed SpGEMM operation  with `Matrix::multiply` [#2047](https://github.com/ginkgo-project/ginkgo/pull/2047)
+ Add a distributed transpose operation  with `Matrix::transpose` [#2097](https://github.com/ginkgo-project/ginkgo/pull/2097)
+ Add nullspace support for iterative solvers [#2110](https://github.com/ginkgo-project/ginkgo/pull/2110)
+ Add a generic generate_reuse interface to LinOpFactory [#2116](https://github.com/ginkgo-project/ginkgo/pull/2116), and support PGM [#2117](https://github.com/ginkgo-project/ginkgo/pull/2117)
+ Add non-blocking stream support for CUDA/HIP [#2119](https://github.com/ginkgo-project/ginkgo/pull/2119)
+ Add support for pool allocators (Umpire) [#2125](https://github.com/ginkgo-project/ginkgo/pull/2125)
+ Add reading of gzip-compressed matrices [#2139](https://github.com/ginkgo-project/ginkgo/pull/2139)
+ Add a config::write that enables writing of the solver config [#2132](https://github.com/ginkgo-project/ginkgo/pull/2132)
+ Add support for different initial guess modes to GMRES [#2149](https://github.com/ginkgo-project/ginkgo/pull/2149)
+ Add a public workspace that a user can extract to minimize allocations, and improve application memory usage. [#2127](https://github.com/ginkgo-project/ginkgo/pull/2127), [#2128](https://github.com/ginkgo-project/ginkgo/pull/2128), [#2130](https://github.com/ginkgo-project/ginkgo/pull/2130)

### Improvements
+ Simplified interface for specifying stopping criteria that doesn't need a ValueType [#1947](https://github.com/ginkgo-project/ginkgo/pull/1947)
+ `array::resize_and_reset` is now exception-safe when the allocation fails [#1963](https://github.com/ginkgo-project/ginkgo/pull/1963)
+ Improved Csr srow computations, and tuned Csr CUDA/HIP kernels [#2145](https://github.com/ginkgo-project/ginkgo/pull/2145)
+ Improved benchmarking harness (enable repetition time captures, updated reference outputs, updated benchmark variants) [#2131](https://github.com/ginkgo-project/ginkgo/pull/2131) and [#2134](https://github.com/ginkgo-project/ginkgo/pull/2134)
+ Reduce the number of copies and allocations in the residual norm stopping criterion [#1897](https://github.com/ginkgo-project/ginkgo/pull/1897), [#1898](https://github.com/ginkgo-project/ginkgo/pull/1898)

### Fixes
+ Fix missing `thrust/tuple.h` header in CCCL 3.3.3 [#2028](https://github.com/ginkgo-project/ginkgo/pull/2028)
+ Fix MSVC nested `initializer_list` in member initialization list and type name difference [#2029](https://github.com/ginkgo-project/ginkgo/pull/2029)
+ Fix MSVC with CMake 4.1+ too many symbols issue [#2049](https://github.com/ginkgo-project/ginkgo/pull/2049)
+ Workaround for cuda 13.3 `typename decltype` issue [#2076](https://github.com/ginkgo-project/ginkgo/pull/2076)
+ Fix benchmark output parsing issue [#2090](https://github.com/ginkgo-project/ginkgo/pull/2090)
+ Fix issue when exceeding CUDA grid limit in col_reduction_2d [#2074](https://github.com/ginkgo-project/ginkgo/pull/2074)
+ Fix OMP reduction, and cpu allocator alignment [#2106](https://github.com/ginkgo-project/ginkgo/pull/2106)
+ Fix IR initial guess defaults to zero [#2120](https://github.com/ginkgo-project/ginkgo/pull/2120)
+ Fix issues pointed out by SonarCloud [#2123](https://github.com/ginkgo-project/ginkgo/pull/2123)
+ Fix multiple issues pointed by clang-tidy, sanitizers and CI. [#2137](https://github.com/ginkgo-project/ginkgo/pull/2137)
+ Fix concurrent benchmark runs when reading `.mtx` files. [#2139](https://github.com/ginkgo-project/ginkgo/pull/2139)
+ Fix PolymorphicObject copies and remove solver and preconditioner copies. [#2159](https://github.com/ginkgo-project/ginkgo/pull/2159)
+ Fix `Stream` logger reading from non-host executors [#2178](https://github.com/ginkgo-project/ginkgo/pull/2178)
+ Fix the CUDA and HIP compile features of the Ginkgo targets [#2181](https://github.com/ginkgo-project/ginkgo/pull/2181)
+ Fix compiling the SYCL batch multi-vector kernels on Windows [#2233](https://github.com/ginkgo-project/ginkgo/pull/2233)
+ Fix wrong results of the merge path CSR SpMV on NVIDIA Blackwell GPUs [#2156](https://github.com/ginkgo-project/ginkgo/pull/2156)
+ Fix missing synchronization in the CUDA and HIP Cholesky factorization, SpGEMM reuse and CSR lookup kernels [#2221](https://github.com/ginkgo-project/ginkgo/pull/2221)
