Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This version is compatible with Julia v1.2.

#### Breaking changes

* Outsource `Properties` module to new [MathematicalPredicates.jl](https://github.com/JuliaReach/MathematicalPredicates.jl) package ([#746](https://github.com/JuliaReach/Reachability.jl/pull/746), [#748](https://github.com/JuliaReach/Reachability.jl/pull/748))
* Relax type restriction of `Flowpipe` ([#759](https://github.com/JuliaReach/Reachability.jl/pull/759))
* Upper-bound Julia version to v1.2 because of an "unreachable reached" error ([#757](https://github.com/JuliaReach/Reachability.jl/pull/757))

#### Features

*

#### Bug fixes

* Fix usage of `SparseReachSet` in `BFFPS19` ([#750](https://github.com/JuliaReach/Reachability.jl/pull/750))

#### Enhancements

* Remove redundant order reduction in `GLGM06`, homogeneous case ([#756](https://github.com/JuliaReach/Reachability.jl/pull/756))
* Bump `LazySets` ([#760](https://github.com/JuliaReach/Reachability.jl/pull/760))
* Revise order reduction in GLGM06 ([#751](https://github.com/JuliaReach/Reachability.jl/pull/751))

#### Other

* 