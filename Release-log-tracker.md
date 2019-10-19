Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This version is compatible with Julia v1.2.

#### Breaking changes

* decomposing algorithms now return a `SparseReachSet` instead of a `ReachSet` ([#676](https://github.com/JuliaReach/Reachability.jl/pull/676))
* revised projection ([#676](https://github.com/JuliaReach/Reachability.jl/pull/676))
* continuous-post operator `TMJets` now returns a flowpipe with concrete set types to account for a change in `LazySets` ([#695](https://github.com/JuliaReach/Reachability.jl/pull/695))

#### Features

* discretize using matrix interval remainder ([#659](https://github.com/JuliaReach/Reachability.jl/pull/659))
* reachability algorithm for LTI systems with interval matrices using zonotopes ([#681](https://github.com/JuliaReach/Reachability.jl/pull/681)) and a decomposed version thereof ([#688](https://github.com/JuliaReach/Reachability.jl/pull/688))
* coordinate transformations are now properly reversed ([#689](https://github.com/JuliaReach/Reachability.jl/pull/689))

#### Bug fixes

* added a missing import of `SparseArrays` in `Utils` module ([#674](https://github.com/JuliaReach/Reachability.jl/pull/674))
* fixed Schur transformation ([#689](https://github.com/JuliaReach/Reachability.jl/pull/689))

#### Enhancements

* improved `ConcreteDiscretePost` operator ([#650](https://github.com/JuliaReach/Reachability.jl/pull/650))
* added `AbstractReachSet` as new supertype of reach-set wrappers ([#676](https://github.com/JuliaReach/Reachability.jl/pull/676))
* properties are now checked after taking the intersection with the invariant ([#692](https://github.com/JuliaReach/Reachability.jl/pull/692))

#### Other

* use TaylorIntegration v0.6.0 ([#682](https://github.com/JuliaReach/Reachability.jl/pull/682))
* removed broken `@relpath` macro ([#697](https://github.com/JuliaReach/Reachability.jl/pull/697))