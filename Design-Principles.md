These design principles aims to explain the philosophy behind `funbiogeo`.

# Scope

`funbiogeo` aims to be a package that helps scientists/practitioners to work in functional biogeography. The goal is to ease and automate some steps that are generally reimplemented by everyone. This would help standardizing functional biogeography analyses.

# Dependencies

The goal of `funbiogeo` is not to implement ways of computing functional diversity indices. It should depends on external packages for that.

To ease maintenance `funbiogeo` should depend on a minimal number of external packages. However, three types of dependencies are inevitable following the scope of `funbiogeo`:

1. packages that are used to read input data such as `raster` or `sf`,
1. packages used to compute functional diversity indices like `fundiversity` or `funrar`,
1. packages to visualize data such as `ggplot2`.

Because `funbiogeo` is a package aimed at easing a workflow, it will certainly depends on more packages than generally recommended. When multiple packages can be used to achieve similar functions we should consider:

* Is the package we will be depending on still being developped so that if it goes off of CRAN it may be restored quickly?
* Is the package we will be depending on itself depending on only a few packages?
* Has the package we will be depending on great chance of already being installed on users' machines?

If the answers are "yes" to most questions then it could be a suitable package to depend on.

# Functions

## Naming Conventions

Functions should be named following a `snake_case()` syntaxe with all lowercase letters separated by underscores.

To avoid name collision we should prefix all functions names by a prefix `fbg_` as it is done by many packages now.

## Arguments

As many functions will use similar arguments, they should be named similarly between functions.
To ease the burden on users, these arguments should also be similarly ordered when that is possible.

# Inputs

The basic data manipulated in `funbiogeo` are:

* sites x species occurrence/abundance matrix,
* species x traits matrix,
* sites x environment matrix,
* sites x locations object.

## A note on (taxonomic and spatial) scales

Throughout the package we are sites and species because it would the most common use case but `funbiogeo` does not actually enforce any specific definitions of taxonomic and spatial scales. As such the entities we call "species" could be sub-species, individuals, genotypes, or even entire communities depending on the way the user define them. Similarly "sites" could be at whatever scale the user is interested in. `funbiogeo` should work whatever the users' definitions of these scales and be agnostic about them.

## Basic objects, basic classes

For simple input data the most standard R objects and classes should be used.

We input objects should be assumed to be `data.frame` as they are the most widespread object in R.

* **sites x species matrix** should be `data.frame` (or a `matrix`) in the most common format as used by other packages (`vegan` & others): with **sites** as **rows** and **species** as **columns**. Sites names would be used as row names and species names as column names. The intersection of between one column and one row gives the occurrence/abundance of a species in a given site. This matrix should contain only numeric values, if of occurrence with only 0 and 1, if of abundance only positive integer values, if of cover real values between 0 and 100, and if basal area than any possible positive real values.
* **species x traits matrix** should be `data.frame` (or a `matrix`) in the most common format as used by other packages (`vegan` & others): with **species** as rows and **traits** as columns. Species names would be used as row names and trait names as column names. The intersection between one column and one row gives the trait of a species. Note that not all traits may be continuous.
* **sites x environment matrix** should be `data.frame` (or a `matrix`) with **sites** as rows and **environmental variables** as columns.

## Complex objects 

Site-location objects or environmental layers could be more complex objects than simple `data.frame` and/or `matrix`. Only standard format should be used to defined them:

* **sites x locations objects** are assumed to be `sf` objects (or coercible to `sf` such as `sp` objects) that define the location of sites, the first attribute column would define site names. These objects could be spatial points or spatial polygons to define the sites.
* **environmental layers** are assumed to be `raster` objects that define the variation in a continuous environmental variable. 

# Internal representation

As `funbiogeo` manipulates similar information across all functions, it would tempting to develop a custom class to work with it.
But custom classes can be cumbersome to use and can abstract away the details of the dataset to the users.

If at any point be need to define a classe in `funbiogeo` we should probably define an S3 class as it the simplest class system R. S4 classes are too rigid, and R6 classes are out of scope as too complex for `funbiogeo`.

# Outputs

## Most simple outputs types as possible

## As little transformation as possible

# Coding style

We are coding for humans and not machines, so the coding style should be as spaced as possible.
We will be following the conventions from [the tidyverse style guide](https://style.tidyverse.org/)
