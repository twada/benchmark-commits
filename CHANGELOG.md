# Changelog

## [0.5.1](https://github.com/twada/benchmark-commits/compare/v0.5.0...v0.5.1) (2026-12-17)


### Bug Fixes

* **deps:** update runtime dependencies to non-vulnerable versions ([#24](https://github.com/twada/benchmark-commits/issues/24)) ([7b2d34e](https://github.com/twada/benchmark-commits/commit/7b2d34ec91f34d8786472f70eca952663660aaa3))

## [0.5.0](http://github.com/twada/benchmark-commits/releases/tag/v0.5.0) (2025-04-25)


### Features

* Add benchmarkDiffWithBaseline for performance validation ([ADR-004](./docs/adr-004-benchmark-diff-with-baseline.en.md))
  * Add new specialized API for comparing current branch against a baseline
  * Implement automatic performance threshold validation
  * Add support for CI/CD integration with exit code control
  * Add detailed performance reporting with pass/fail indicators
  * Add comprehensive documentation and usage examples
* Improve error logging in benchmark execution ([ADR-005](./docs/adr-005-error-logging-in-suite-setup.en.md))
  * Add proper error reporting for asynchronous benchmark failures
  * Move BenchmarkLogger interface to suite-setup module
  * Support custom logger implementations for better debugging
  * Add example of custom logger implementation


## [0.4.0](http://github.com/twada/benchmark-commits/releases/tag/v0.4.0) (2025-04-07)


### Features

* Support Promise-based asynchronous benchmarks ([ADR-001](./docs/adr-001-promise-based-async-benchmarks.en.md))
  * Added support for async/await pattern in benchmark functions
  * Improved error handling for asynchronous benchmarks
  * Modern syntax with cleaner Promise-based approach
* Implement explicit benchmark registration interface ([ADR-002](./docs/adr-002-explicit-benchmark-registration.en.md))
  * Added explicit `syncBench` and `asyncBench` functions to register benchmark functions
  * Updated all examples and documentation
  * Added migration guide
* Add blackhole feature to prevent JIT optimization ([ADR-003](./docs/adr-003-blackhole-for-preventing-optimization.en.md))
  * Added `blackhole` function to prevent dead code elimination
  * Updated all examples to use the blackhole function
  * Added dedicated example file demonstrating optimization prevention

### BREAKING CHANGES

* Removed support for direct function returns
* Removed support for Deferred pattern


### Migration Guide From v0.3.x to v0.4.x

Version 0.4.0 introduces a breaking change in the API for registering benchmark functions. 
The main changes are:

1. Explicit registration functions `syncBench` and `asyncBench` are now required
2. Traditional Deferred pattern is no longer supported
3. Direct function returns are no longer supported

#### Migrating Synchronous Benchmarks

Before:
```javascript
runBenchmark(specs, ({ suite, spec, dir }) => {
  return () => {
    // Synchronous operation
  };
});
```

After:
```javascript
runBenchmark(specs, ({ suite, spec, dir, syncBench, blackhole }) => {
  return syncBench(() => {
    // Synchronous operation
    const result = someOperation();
    blackhole(result); // Prevent JIT optimization
  });
});
```

#### Migrating Deferred Pattern Async Benchmarks

Before:
```javascript
runBenchmark(specs, ({ suite, spec, dir }) => {
  return (deferred) => {
    setTimeout(() => {
      // Async operation
      deferred.resolve();
    }, 100);
  };
});
```

After:
```javascript
runBenchmark(specs, ({ suite, spec, dir, asyncBench, blackhole }) => {
  return asyncBench(async () => {
    await new Promise(resolve => setTimeout(resolve, 100));
    // Async operation
    const result = await someAsyncOperation();
    blackhole(result); // Prevent JIT optimization
  });
});
```

#### Migrating Promise-based Async Benchmarks

Before:
```javascript
runBenchmark(specs, ({ suite, spec, dir }) => {
  return async () => {
    // Async operation
    await someAsyncOperation();
  };
});
```

After:
```javascript
runBenchmark(specs, ({ suite, spec, dir, asyncBench, blackhole }) => {
  return asyncBench(async () => {
    // Async operation
    const result = await someAsyncOperation();
    blackhole(result); // Prevent JIT optimization
  });
});
```


## [0.3.1](http://github.com/twada/benchmark-commits/releases/tag/v0.3.1) (2023-12-30)


### Bug Fixes

* wait for rmSync finish removing work dir ([931ef957](http://github.com/twada/benchmark-commits/commit/931ef957d76cbc5eb344b16b6ea239bd3c12b7ca))


## [0.3.0](http://github.com/twada/benchmark-commits/releases/tag/v0.3.0) (2023-12-24)


### Features

* `prepare` option to configure multi-step preparations ([e9953743](http://github.com/twada/benchmark-commits/commit/e995374385c17f33d60986d89bd6b9d9987f0a21))
* `workspace` option to work with monorepo ([c89fc8f5](http://github.com/twada/benchmark-commits/commit/c89fc8f5c595c495c8249d28fa25f0ba2074a0d4))
  * now `dir` points to workspace when workspace option is provided ([8aaa1688](http://github.com/twada/benchmark-commits/commit/8aaa1688deb9fac77a9afc7aff7ce34e50fe8dc4))


## [0.2.0](http://github.com/twada/benchmark-commits/releases/tag/v0.2.0) (2023-12-18)


### Features

* [Move codebase to TypeScript](https://github.com/twada/benchmark-commits/pull/2)
* [Support deferred function](https://github.com/twada/benchmark-commits/pull/3)
* strict arity check of parameters ([4573abcd](http://github.com/twada/benchmark-commits/commit/4573abcde6127a6c4b62ded7605b2f6be5681814))
* **tsconfig:** set compilerOptions.module and compilerOptions.moduleResolution to "node16" ([a4b8eb5d](http://github.com/twada/benchmark-commits/commit/a4b8eb5dc0d0c469539e61c2d2a1cc6a3f270a69))


## [0.1.0](http://github.com/twada/benchmark-commits/releases/tag/v0.1.0) (2022-07-25)


### Features

* first release
