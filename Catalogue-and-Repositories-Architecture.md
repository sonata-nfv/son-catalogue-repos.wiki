### Catalogue Internal Architecture

The SP Catalogue is composed by different collections of PD, NSD, VNFD, and son-package (binary package). The SP Catalogue not only serves as the storage point for all the NSDs, VNFDS, son-packges, etc. in the SONATA SP but also enable access to these descriptors for other developers. In terms of implementation, a MongoDB acts as the main storage for each collection, i.e., NSD, VNFD, and PD maps to a separate collection within the database. Hence, the schema of each collection in a database is adaptable to the structure of the descriptor stored. A REST API, as front-end to the database, enables access for the SP Gatekeeper to retrieve or store descriptors in the SP Catalogues. The SP Catalogue accepts NSDs, VNFDs, PDs in both YAML and JSON format.

