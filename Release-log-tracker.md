Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This version is compatible with Julia v1.2.

#### Breaking changes

* 

#### Features

* discretize using matrix interval remainder ([#659](https://github.com/JuliaReach/Reachability.jl/pull/659))
* reachability algorithm for LTI systems with interval matrices using zonotopes ([#681](https://github.com/JuliaReach/Reachability.jl/pull/681))

#### Bug fixes

* added a missing import of `SparseArrays` in `Utils` module ([#674](https://github.com/JuliaReach/Reachability.jl/pull/674))

#### Enhancements

* improved `ConcreteDiscretePost` operator ([#650](https://github.com/JuliaReach/Reachability.jl/pull/650))

#### Other

* use TaylorIntegration v0.6.0 ([#682](https://github.com/JuliaReach/Reachability.jl/pull/682))