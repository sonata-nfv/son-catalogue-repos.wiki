SONATA SP Catalogue and Repositories (son-catalogue-repos) merges both Catalogue and Repositories APIs into one component.

Some highlights of SP Catalogue and Repositories component: 
* Mainly composed by MongoDB with REST enabled APIs
* Dedicated MongoDB at Service Platform level, connected to shared APIs between Catalogues and Repositories, logically separated.
* Catalogue and Repositories APIs directly interacts with the SP Gatekeeper
```
                                           o REST API
                                           |
                                           |
+------------------------------------------+--------------------------------------------+
|                                  son-catalogue-repos                                  |
|   +------------------------+ +-------------------------+ +------------------------+   |
|   | NS Instance Repository | | VNF Instance Repository | |       Catalogue        |   |
|   +------------------------+ +-------------------------+ +------------------------+   |
+------------------------------------------+--------------------------------------------+
                                           |
                                           |
             +-----------------------------+-----------------------------+
             |                     MongoDB collections                   |
             +-----------------------------+-----------------------------+
```

### Catalogue Internal Architecture

The SP Catalogue is composed by different APIs that provide access to collections of PD, NSD, VNFD, and son-package (binary package).

The SP Catalogue not only serves as the storage point for all the NSDs, VNFDS, son-packages, etc. in the SONATA SP but also enable access to these descriptors for other developers. In terms of implementation, a MongoDB acts as the main storage for each collection, i.e., NSD, VNFD, and PD maps to a separate collection within the database. Hence, the schema of each collection in a database is adaptable to the structure of the descriptor stored.

```
                         o REST API
                         |
                         |
+------------------------+------------------------+
|                son-catalogue-repos              |
|    +--------------+ +------------------------+  |
|    | Repositories | |       Catalogue        |  | 
|    +--------------+ +-----------o------------+  |
|                                 |               |
+---------------------------------+---------------+
                                  |
                                  |
    +-----------------------------+------------------------------+
    |                     MongoDB collections                    |
    |  +----------------------+ +------+ +--------+ +---------+  |
    |  | son-packages (files) | |  PDs | |  NSDs  | |  VNFDs  |  |
    |  +----------------------+ +------+ +--------+ +---------+  |
    +------------------------------------------------------------+
```

A REST API, as front-end to the database, enables access for the SP Gatekeeper to retrieve or store descriptors in the SP Catalogues.
The SP Catalogue accepts NSDs, VNFDs, PDs in both YAML and JSON format.

### Repositories Internal Architecture

The SP Repositories are designed to hold the information about services, functions, monitoring and resources, provided by the Infrastructure Abstraction for every instantiation. Similarly to the Catalogue, it is composed of different APIs that access to the NS Instance Repository and VNF Instance Repository.

```
                         o REST API
                         |
                         |
+------------------------+------------------------+
|                son-catalogue-repos              |
|    +--------------+ +------------------------+  |
|    | Repositories | |       Catalogue        |  | 
|    +-------o------+ +------------------------+  |
|            |                                    |
+------------+------------------------------------+
             |                     
             |                     
    +--------+---------------------------------------------------+
    |                     MongoDB collections                    |
    |  +------------------------+   +-------------------------+  |
    |  | NS Instance Repository |   | VNF Instance Repository |  |
    |  +------------------------+   +-------------------------+  |
    +------------------------------------------------------------+
```

The NS Instance Repository stores data records from the Network Services Instances which are running in the Platform. It consists of a service access to the MongoDB database.

The VNF Instance Repository plays the role of a data container of VNF instances records. As the NS Instance Repository, it consists of a service access to the MongoDB database too.