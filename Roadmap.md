This is the official planning page for the ARMI framework.


# v0.5.0

> Success! [Released on 2024-12-14](https://github.com/terrapower/armi/releases/tag/0.5.0).


# v0.5.1

> March, 2025

This will be a quick turn-around release for internal things, like software qualification.

## Must Have

* [x] [Open-Source ARMI Requirements](https://github.com/terrapower/armi/issues/2064)
* [x] [Fixing custom isotopics for fluids](https://github.com/terrapower/armi/pull/2071)
* [x] [Making material modifications more robust against type errors](https://github.com/terrapower/armi/pull/2046)
* [x] [Fixing AZS IDs for natural nuclides](https://github.com/terrapower/armi/pull/2049)
* [x] [Making sure SFPs have spatial grids](https://github.com/terrapower/armi/pull/2082)
* [x] [Allowing XS codes to be lower case](https://github.com/terrapower/armi/pull/2069)
* [x] [Applying expansion for material composition changes](https://github.com/terrapower/armi/pull/2077)
* [x] [Accounting for parent symmetry in component flux calculation](https://github.com/terrapower/armi/pull/2068)
* [x] [Correctly calculate wetted perimeter for depletable components](https://github.com/terrapower/armi/pull/2067)

## Should Have

* [x] [Finally change `Database3` to `Database`](https://github.com/terrapower/armi/issues/1673)
* [x] [Update docs to Python 3.13](https://github.com/terrapower/armi/issues/2047) (1-3 days)
* [ ] [Add CI for ARMI System Tests](https://github.com/terrapower/armi/issues/2062)
* [ ] [Reduce the trickiness of `ArmiObject.setNumberDensities()` by moving it to `Component`](https://github.com/terrapower/armi/issues/1374) (1-3 days)

## Nice-to Have

* [ ] [Remove the Operator from the Reactor](https://github.com/terrapower/armi/issues/830) (1-3 days)


# v0.6.0

> 2025, October-ish timeline

## Must Have

* [ ] [Move Global Nuclides out of the global scope](https://github.com/terrapower/armi/issues/473) (5-10 days)
* [ ] [Remove references to geom files in the code](https://github.com/terrapower/armi/issues/450) (2-4 days)
* [ ] [numMoves is different between cases depending on numProcessors](https://github.com/terrapower/armi/issues/1590)
* [ ] [Pin pitch in HexBlocks can be inconsistent with grid definitions](https://github.com/terrapower/armi/issues/1402)
* [ ] TBD

## Should Have

* [ ] [AM242 specification issue](https://github.com/terrapower/armi/issues/1757) (1-3 days)
* [ ] [Database cannot recall user materials](https://github.com/terrapower/armi/issues/609)
* [ ] TBD

## Nice-to Have

* [ ] [Organize the `armi/tests/` directory and `armi/testing/` module](https://github.com/terrapower/armi/issues/1867)
* [ ] TBD


# v1.0.0

> No firm timeline.

This is the big one. This release is meant to be the line in the sand where ARMI's API is made stable. And ARMI will be feature-rich without including the science or engineering calculations within ARMI.

## Features

* [x] [Allow ARMI DBs to be opened without the `App` that created them](https://github.com/terrapower/armi/discussions/1688)
* [ ] [Composites should be able to have children that are Composites](https://github.com/terrapower/armi/issues/1008)
* [ ] [Find and eliminate all hex assembly assumptions](https://github.com/terrapower/armi/issues/1448)
* [ ] [Materials redesign: move from code to YAML data files](https://github.com/terrapower/armi/discussions/767)
* [ ] [Meaningful assem Sort Order](https://github.com/terrapower/armi/issues/1679)
* [ ] [Matrix input on BP](https://github.com/terrapower/armi/issues/1143)

## Architecture

* [ ] [Move Global Nuclides out of the global scope](https://github.com/terrapower/armi/issues/473) (1-10 days)
* [ ] [Finish removing large and important things from the global scope](https://github.com/terrapower/armi/discussions/1360)
* [ ] [Remove XML geom files completely](https://github.com/terrapower/armi/issues/450)
* [ ] [Redesign of migration scripts](https://github.com/terrapower/armi/issues/1657)
* [ ] [De-homogenization of Number Densities](https://github.com/terrapower/armi/issues/1374)
* [ ] [Defining Custom material properties in the blueprints](https://github.com/terrapower/armi/issues/535)

## Quality Assurance

* [ ] [Remove ARMI's unit tests from the API, and create `armi.testing`](https://github.com/terrapower/armi/discussions/1955)
* [ ] [Choose a type system: type hints, or NumPy docs](https://github.com/terrapower/armi/discussions/1635) or [other](https://github.com/terrapower/armi/discussions/493)
* [x] [Remove use of NumPy defunct jagged arrays](https://github.com/terrapower/armi/issues/246) and thus support Python 3.12
* [x] [Finally change `Database3` to `Database`](https://github.com/terrapower/armi/issues/1673)

## User Interface

* [ ] Improved user experience with preparing input files and analyzing output files
    * Possibly along the lines of [NEAMS Workbench](https://www.ornl.gov/onramp/neams-workbench) or something web-based

## Plugin Ecosystem

* [ ] Finish [the ARMI OpenMC plugin](https://github.com/terrapower/armicontrib-openmc)
* [ ] ARMI input model for the [BEAVRS benchmark](https://github.com/terrapower/armi/issues/262)
* [ ] ARMI plugin for INL's Deep Lynx
