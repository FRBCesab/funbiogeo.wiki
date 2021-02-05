These design principles aims to explain the philosophy behind funbiogeo.

# Scope

funbiogeo aims to be a package that helps scientists/practitioners to work in functional biogeography. The goal is to ease and automate some steps that are generally reimplemented by everyone. This would help standardizing functional biogeography analyses.

# Dependencies

The goal of funbiogeo is not to implement ways of computing functional diversity indices. It should depends on external packages for that.

To ease maintenance funbiogeo should depend on a minimal number of external packages. However, three types of dependencies are inevitable following the scope of funbiogeo:

1. packages that are used to read input data such as `raster` or `sf`,
1. packages used to compute functional diversity indices like `fundiversity` or `funrar`,
1. packages to visualize data such as `ggplot2`.

Because funbiogeo is package aimed at easing a workflow, it will certainly depends on more packages than generally recommended. When multiple packages can be used to achieve similar functions we should consider:

* Is the package we will be depending on still being developped so that if it goes off of CRAN it may be restored quickly?
* Is the package we will be depending on itself depending on only a few packages?
* Has the package we will be depending on great chance of already being installed on users' machines?

If the answers are "yes" to most questions then it could be a suitable package to depend on.

# Functions

## Naming Conventions

Functions should be named following a `snake_case` syntaxe with all lowercase letters separated by underscores.

To avoid name collision we should prefix all functions names by a prefix `fbg_` as it is done by many packages now.

## Arguments

As many functions will use similar arguments, they should be named similarly between functions.
To ease the burden on users, these arguments should also be similarly ordered when that is possible.

# Inputs

## Basic classes

## Most used representation first

# Internal representation

S3 class for the sake of simplicity. S4 classes are too rigid, and R6 classes are out of scope as too complex for the goal.

# Outputs

## Most simple outputs types as possible

## As little transformation as possible

# Coding style

We are coding for humans and not machines, so the coding style should be as spaved as possible.
We will be following the conventions from [the tidyverse style guide](https://style.tidyverse.org/)
