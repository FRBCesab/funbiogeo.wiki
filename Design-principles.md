These design principles aims to explain the philosophy behind funbiogeo.

# Scope

funbiogeo aims to be a package that helps scientists/practitioners to work in functional biogeography. The goal is to ease and automate some steps that are generally reimplemented by everyone. This would help standardizing functional biogeography analyses.

# Dependencies

The goal of funbiogeo is not to implement ways of computing functional diversity indices. It should depends on external packages for that.

To ease maintenance funbiogeo should depend on a minimal number of external packages. However, two types of dependencies are inevitable following the scope of funbiogeo:

1. packages that are used to read input data such as `raster` or `sf`,
1. packages used to compute functional diversity indices like `fundiversity` or `funrar`.

We could also mention packages used to visualize data such as `ggplot2`.

# Functions

## Naming Conventions

Naming conventions. `snake_case`. package prefix.

## Arguments

Similar named arguments, similar order in arguments, similar named functions.

# Inputs

## Basic classes

## Most used representation first

# Internal representation

S3 class for the sake of simplicity. S4 classes are too rigid, and R6 classes are out of scope as too complex for the goal.

# Outputs

## Most simple outputs types as possible

## As little transformation as possible

# Coding style

Coding for humans not machines.
