The Catalogue and Repositories are two Service Platform actors that share their implementation in a single component (son-catalogue-repos) inside the Service Platform architecture, which mainly includes RESTful APIs and the databases.

The Catalogue component part is responsible for the storage for NSDs, VNFDs, PDs and SONATA packages (files called son-packages). Access to the Service Platform Catalogue endpoints is only available through the SP Gatekeeper component.

The Repositories were designed to hold the information about services, functions, monitoring and resources, provided by the Infrastructure Abstraction for every instantiation.

# Features

The following list enumerates all the features the SONATA's Catalogue and the Repositories supports. It is a dynamic page that is being regularly updated to complete its set of features.

## Packages

* [[Package on-boarding|Package on-boarding feature]]
* [[Package updating|Package updating feature]]
* [[Package downloading|Package downloading feature]]
* [[Package descriptor downloading|Package descriptor downloading feature]]

## Services

* [[Service descriptor downloading|Service descriptor downloading feature]]
* [[Service instantiation|Service instantiation feature]]
* [[Service instance monitoring|Service instance monitoring feature]]

## Functions

* [[Function descriptor downloading|Function descriptor downloading feature]]
* [[Function instantiation|Function instantiation feature]]: this is new, and needed for Pilot #3 (SP-to-SP)
* [[Function instance monitoring|Function instance monitoring feature]]