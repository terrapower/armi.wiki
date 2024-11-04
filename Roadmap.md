This is the official planning page for the ARMI framework.


# v0.5.0

> 2024, November-ish timeline

The focus of this release will be paying off our technical debt. Though some new features are in the works, most notably in assembly axial expansion and more detailed modeling of fuel pins.

## Must Have

* `HexGrid` work
  * [x] [Location of pins in tips-up hexagonal grid is off by 60 degrees](https://github.com/terrapower/armi/issues/1278)  (1-2 Days)
  * [x] [Incorrect pitch for tips up sub-block pin grid](https://github.com/terrapower/armi/issues/1284)  (1-3 days)
* [x] [Clean up the overly-specific methods in `ArmiObject`](https://github.com/terrapower/armi/issues/1375)
* [X] [Make EOC available in the DB](https://github.com/terrapower/armi/issues/1100) (1-5 days)
* [X] [Make the Doppler constant param `VOLUME_INTEGRATED`](https://github.com/terrapower/armi/pull/1659)
* [X] [Inherit XS Settings when creating a new XS ID](https://github.com/terrapower/armi/pull/1653)
* [x] [Move `dochelpers.py` out of ARMI and into the `/doc/` directory](https://github.com/terrapower/armi/issues/1661)
* [ ] [Axial Expansion with multiple Pin types](https://github.com/terrapower/armi/pull/1376)

## Should Have

* [x] [Remove use of NumPy defunct jagged arrays](https://github.com/terrapower/armi/issues/246) and thus support Python 3.12
* [x] Get code coverage over 90%.  (0-5 days)
* [x] [Support for ex-core systems](https://github.com/terrapower/armi/issues/262)
* [ ] [Reduce the trickiness of `ArmiObject.setNumberDensities()` by moving it to `Component`](https://github.com/terrapower/armi/issues/1374) (1-3 days)

## Nice-to Have

* [x] [Force parameters to have descriptions](https://github.com/terrapower/armi/issues/1348)
* [x] [Force settings to have descriptions](https://github.com/terrapower/armi/issues/1734)
* [x] Support Python 3.12
* [x] [Support Python 3.13](https://github.com/terrapower/armi/issues/1827)
* [ ] [Remove the Operator from the Reactor](https://github.com/terrapower/armi/issues/830) (1-3 days)


# v1.0.0

> No firm timeline.

This is the big one. This release is meant to be the line in the sand where ARMI's API is made stable. And ARMI will be feature-rich without including the science or engineering calculations within ARMI.

## Features

* [x] [Allow ARMI DBs to be opened without the `App` that created them](https://github.com/terrapower/armi/discussions/1688)
* [ ] [Composites should be able to have children that are Composites](https://github.com/terrapower/armi/issues/1008)
* [ ] [Find and eliminate all hex assembly assumptions](https://github.com/terrapower/armi/issues/1448)
* [ ] [Materials redesign](https://github.com/terrapower/armi/discussions/767)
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
* [ ] [Finally change `Database3` to `Database`](https://github.com/terrapower/armi/issues/1673)

## User Interface

* [ ] Improved user experience with preparing input files and analyzing output files
    * Possibly along the lines of [NEAMS Workbench](https://www.ornl.gov/onramp/neams-workbench) or something web-based

## Plugin Ecosystem

* [ ] Finish [the ARMI OpenMC plugin](https://github.com/terrapower/armicontrib-openmc)
* [ ] ARMI input model for the [BEAVRS benchmark](https://github.com/terrapower/armi/issues/262)
* [ ] ARMI plugin for INL's Deep Lynx
