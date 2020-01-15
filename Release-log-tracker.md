Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This version is compatible with Julia v1.2.

#### Breaking changes

* Added `Flowpipe` type ([#719](https://github.com/JuliaReach/Reachability.jl/pull/719)); this changed the internal interface for algorithms and the result type `ReachSolution`

#### Features

*

#### Bug fixes

* Fixed property checking with `BFFPSV18` algorithm when N == 1 and using multiple blocks ([#721](https://github.com/JuliaReach/Reachability.jl/pull/721))

#### Enhancements

* Restored compatibility with new version of `LazySets` ([#725](https://github.com/JuliaReach/Reachability.jl/pull/725))

#### Other

*