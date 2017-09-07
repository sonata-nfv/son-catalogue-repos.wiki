The Catalogue and Repositories are two Service Platform actors that share their implementation in a single component (son-catalogue-repos) inside the Service Platform architecture, which mainly includes RESTful APIs and the databases.

The Catalogue component part is responsible for the storage for NSDs, VNFDs, PDs and SONATA packages (files called son-packages). Access to the Service Platform Catalogue endpoints is only available through the SP Gatekeeper component.

The Repositories were designed to hold the information about services, functions, monitoring and resources, provided by the Infrastructure Abstraction for every instantiation.

# Features

The following list enumerates all the features supported by both SONATA's Catalogue and the Repositories. It is a dynamic page that is being regularly updated to complete its set of features.

## Catalogue

The Service Platform (SP) Catalogue includes the following features: 
* **Storage**: The SP Catalogue is responsible for storing the PDs, NSDs, VNFDs, and son-packages (binary packages) in the database. The descriptors are required by other SONATA components for development, selection, and instantiation of network services.
* **Retrieval**: The SP Catalogue enables the retrieval of stored PDs, NSDs, VNFDs, and son-packages via a REST API. It allows both a single or bulk retrieval of descriptors.
* **Update**: The SP Catalogue allows updating PDs, NSDs, VNFDs, and son-packages via the REST API. 
* **Status**: The SP Catalogue allows checking or setting the status of a PD, NSD, VNFD, and son-packages via the REST API. The status reflects if the descriptor is either active or inactive for service instantiation. 
* **Delete**: The REST API of SP Catalogue allows deleting packages using dependencies algorithm to detect packages and descriptors that might present dependencies to other packages. It is not possible to delete particular PD, NSD, VNFD, and through the SP Gatekeeper API, however the Catalogue includes ways to delete single descriptors as maintenance methods.

Supported features highlights per data type are listed next:
### Packages (PD and son-packages)
* Package on-boarding
* Package updating
* Package downloading
* Package descriptor downloading

### Services (NSD)
* Service on-boarding
* Service descriptor downloading
* Service updating
* Service instantiation

### Functions (VNFD)
* Function on-boarding
* Function descriptor downloading
* Function updating
* Function instantiation


## Repositories
Repositories contain the Network Service (NS) Instance Repository and Virtual Network Function (VNF) Instance Repository.

### NS Instance Repository

In the SONATA Service Platform the Network Service Instances Repository stores data from the Network Services Instances which are running in the Platform. The Network Service Record will be stored with a unique universal identifier UUID, together with all the fields resulting from the instantiation process. 

The features of this Network Service Repository are the following: 
* **Create an NS Record**: The NS Instance Repository is responsible for storing Network Service Records, after a request from the SLM, to be retrieved later.
* **Retrieve an NS Record**: The stored NSR is retrieved from the NS Instance Repository.
* **Update an NS Record**: The Service Lifecycle Management can update the Network Service Record stored in the NS Instance Repository.
* **Delete an NS Record**: The Service Lifecycle Management can delete the Network Service Record stored in the NS Instance Repository.

### VNF Instance Repository

In the SONATA Service Platform, the VNF Instance Repository plays the role of a data container of VNF instances. These records are created to index the virtualized resources allocated to each VNF instance and include sufficient information to allow future changes to the deployed VNF through the virtualized network functions lifecycle management. 

The VNF Instance Repository implements the following functionalities: 
* **Retrieving VNF Instances**: The repository contains the list of VNF instances deployed in the service platform, information that can be retrieved, including all the data of the instance.
* **Creating New VNF Instances**: One feature of the VNF repository is the ability to create new network function instances in the service platform.
* **Updating VNF Instances**: Another important functionality is updating the existing instances information, especially relevant in the lifecycle management.
* **Deleting VNF Instances**: Another use case is the deletion of VNF instances.