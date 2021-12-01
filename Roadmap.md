This is a place to collect the general idea of where the ARMI framework is going. 

# Roadmap

## Capabilities and Features

* Better **representation of ex-core structures** will be added to expand the scope of the ARMI framework beyond a core focus to more equipment that heavily impacts cost estimating and safety/licensing analysis. In addition, this could pave the road for the ARMI framework to be the platform for digital twins of all plants, it could be leveraged for preventative/predictive maintenance research that could drive O&M costs at operating plants.

* The ARMI framework was developed with sodium-cooled fast reactors and molten salt reactors as its primary users, and thus has some assumptions that work best with these reactors. We'd like to **expand the ARMI framework's capabilities to more naturally handle additional reactor types**, including water-cooled reactors and TRISO-fueled reactors, among others.


## Software Architecture

* It would be good to have more type checking, especially around the API. (#493)


## Quality Assurance

* Code Coverage. At the time of this writing, the code coverage for this project is 80%; but 90% would be ideal.
* Requirements. We would like to issue formal requirements and tie them to specific implementation documentation and tests, possibly using [sphinx-needs](https://sphinxcontrib-needs.readthedocs.io/en/latest/configuration.html).


## User Interface

* Improved user experience with preparing input files and analyzing output files is desired, possibly along the lines of e.g. [NEAMS Workbench](https://www.ornl.gov/onramp/neams-workbench) or with a web-based interface.


## Users

* We would like to have more active users and contributors in more research groups, companies, and elsewhere.


## Plugin Ecosystem

* We want to see an ARMI plugin to OpenMC (#11).
* We'd love to see an ARMI input model of BEAVRS benchmark (#262).
* We'd like to see an ARMI plugin related to INL's Deep Lynx.


## Project Management and Governance

* Currently, the project is governed by the core development team at TerraPower.

* If/when interest in the ARMI Framework grows, we'd like to set up a governance structure that includes meaningful input from main users, including from academia, other companies, and national labs.

* Soon we will be testing the "GitHub Projects" feature to help coordinate and larger, multi-ticket tasks (#398).


## Style

* We are sorry we used `camelCase`, and are potentially interested in what it would take to convert to PEP8. 