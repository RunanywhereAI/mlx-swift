# RunAnywhere mlx-swift fork

This package follows canonical `ml-explore/mlx-swift` and carries the narrow
PrismML quantization delta required for RunAnywhere's Bonsai catalog:

- 1-bit affine `QuantizedLinear` support;
- optimized symmetric 1/2-bit Metal QMV kernels; and
- a pinned RunAnywhere MLX core submodule containing the matching C++/Metal
  implementation.

Release tag `0.31.8` is RunAnywhere-local bookkeeping. It is based on current
canonical upstream after `0.31.6`; it is not an upstream MLX release. Model
architectures, including Maple, belong in `RunanywhereAI/mlx-swift-lm`, not in
this runtime package.

Before advancing the tag, merge canonical upstream, update the MLX core
submodule from its own canonical base, build the Swift package, and run both
the quantization suite and a real Bonsai model smoke test with the packaged
Metal library.
