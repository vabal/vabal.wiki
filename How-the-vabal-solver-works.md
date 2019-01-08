The main idea behind `vabal` is that each `ghc` version supports one `base` version (the one it gets shipped with),
so given version constraints for the `base` package, to determine whether a `ghc` version can be used,
we just need to check whether the supported `base` version satisfies the version constraints.

Given a cabal file containing the package description, what `vabal` essentially does is (in pseudo-Haskell):
```haskell
let constraints = getAllBaseConstraints pkgDescr
-- Intersect all version constraints, because we need to respect them all!
let baseConstraints = intersectAll constraints

let ghcVersion = findNewestGhcWhoseBaseVersionRespects baseConstraints
```

There is one complication, though: in package descriptions there can be conditional statements, e.g.:
```cabal
if impl(GHC >= 6.4) && os(Linux)
    build-depends: base >=4.10

if flag(bleeding-edge) || impl(GHC >= 8.6.3)
    build-depends: base >=4.13
```
There can be four types of conditions:
- OS condition
- Arch condition
- Flag conditions
- Compiler version conditions

The dependencies of the package usually depend on the value of these conditions, so before we can precisely determine the dependencies of the package, we first need to configure it so that all conditional statements disappear.

The first two types of conditions just depend on the OS and Arch you're on, so they can easily be solved.

On the other hand, flags are meant to be set by the user to alter dependencies or functionality of the package (unset flags that are not *manual* are assigned by cabal so that it's possible to solve constraints, it tries all possible assignments, until one works)

Finally, compiler version conditions are the trickiest to solve, because we don't know which compiler version to use yet (since it's what vabal is trying to find out). The issue is solved similarly to how cabal determines flag values.

We use a SAT-solver like approach:

First of all each compiler condition referring to compilers different from `ghc` are directly considered false, so we will ignore them and just evaluate them to false.

We take each `ghc` compiler condition found in the package, they can be thought of as a `VersionRange` indicating for which `ghc` version the condition is true.

For each compiler condition we can assign a truth value. We say we have a truth assignment when we have assigned to each compiler condition a truth value.

A truth assignment implies constraints on the ghc version, in fact we have:
> VersionRange is true *iff* `ghc` version is in VersionRange

Therefore a truth assignment implies a constraint on the `ghc` version, which can be translated faithfully to a constraint on the `base` package version.

Now, given a flag assignment (provided by the user) and a truth assignment we can fully evaluate conditional statements in the package description and obtain the list of dependencies of the package.
Apart from the base constraints found in the dependencies we must also consider the constraints implied by the truth assignment we are considering.

If we didn't consider these additional constraints, it could happen that the `ghc` version chosen would enable different dependencies, because one of the compiler conditions would evaluate differently
from the truth value determined by the truth assignment.

Here's a strange example:

```cabal
if impl(GHC >= 8.0) -- GHC >=8.0 have base >=4.9
    build-depends: base >=4.0 && <4.1
else
    build-depends: base >=4.9 && <5
```

In this case, if the truth assignment we're using says that `impl(GHC >= 8.0)` is true, we end up with `base >=4.0 && <4.1` dependency, so we end up with a `ghc` version lower than 8.0.
But a `ghc` version lower than 8.0 enables other build-depends which we didn't consider when choosing `ghc`, thus possibly leading to failed package building (like in this perverse case).

Instead, if we also apply the constraint `base >=4.9` that is derived from `impl(GHC >= 8.0)` we can right away say that this truth assignment leads to impossible constraints,
because this is an empty version range that no version can satisfy: `>=4.0 && <4.1 && >=4.9`.

Therefore, we try all possible truth assignments (so that we can traverse all possible if branches paths) until gives us satisfiable constraints.

This algorithm has O(2^n) complexity, where n is the number of unique compiler conditions, so beware. But in regular cabal files, `n <= 12` usually (checked on Hackage db), so this shouldn't be an issue.
