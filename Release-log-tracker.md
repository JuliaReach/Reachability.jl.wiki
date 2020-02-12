Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This version is compatible with Julia v1.2.

#### Breaking changes

* Changed option `:lazy_A⌜R⋂G⌟` from `Bool` to `String` ([#621](https://github.com/JuliaReach/Reachability.jl/pull/621))

#### Features

*

#### Bug fixes

* Fix `ABS07_decomposed` operator with inputs ([#737](https://github.com/JuliaReach/Reachability.jl/pull/737))
* Overapproximate singular maps in `LazyDiscretePost` ([#621](https://github.com/JuliaReach/Reachability.jl/pull/621))

#### Enhancements

* Fix typo in error messages ([#729](https://github.com/JuliaReach/Reachability.jl/pull/729))
* Improved discretization of interval-matrix affine systems ([#732](https://github.com/JuliaReach/Reachability.jl/pull/732))
* Restore compatibility with `MathematicalSystems` ([#733](https://github.com/JuliaReach/Reachability.jl/pull/733))
* Use zonotope decomposition in `ASB07_decomposed` ([#736](https://github.com/JuliaReach/Reachability.jl/pull/736))
* Restore compatibility with `IntervalMatrices` ([#742](https://github.com/JuliaReach/Reachability.jl/pull/742))

#### Other

*