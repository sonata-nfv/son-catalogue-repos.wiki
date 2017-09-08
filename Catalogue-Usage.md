The following command shows how to start the API server for the son-catalogues-repositories:

```sh
rake start
```

or you can use docker-compose to bring it up:

```sh
docker-compose up
```

The Catalogue's API allows the use of CRUD operations to send, retrieve, update and delete descriptors and SONATA files.
The available descriptors include services (NSD), functions (VNFD) and packages (PD) descriptors.
The Catalogue also support storage for SONATA thin files known as SONATA packages (son-packages), the binary files that contain the descriptors.
For testing the Catalogue, you can use the 'curl' tool to send requests to the API. It is required to set the HTTP header 'Content-type' field to '`application/json`' or '`application/x-yaml`' according to your desired format.

The Catalogue's API supports API versioning. New API v2 was introduced in release v2.0 which implements some structure changes in the descriptors and updates the data models.
The API v1 is currently deprecated and is no longer supported by the SONATA Service Platform. It is recommended to use v2 only in a MongoDB database.
A complete list of the API endpoints and methods can be found in the [Catalogue API](https://github.com/sonata-nfv/son-catalogue-repos/wiki/Catalogue-API) section.

### Method GET:

To receive all descriptors you can use the next commands. These examples use `application/json` content type:

```sh
curl -H "Content-Type: application/json" http://localhost:4011/catalogues/api/v2/network-services
```
```sh
curl -H "Content-Type: application/json" http://localhost:4011/catalogues/api/v2/vnfs
```
```sh
curl -H "Content-Type: application/json" http://localhost:4011/catalogues/api/v2/packages
```

To receive a descriptor by its ID:

```sh
curl -H "Content-Type: application/json" http://localhost:4011/catalogues/api/v2/network-services/9f18bc1b-b18d-483b-88da-a600e9255016
```
```sh
curl -H "Content-Type: application/json" http://localhost:4011/catalogues/api/v2/vnfs/9f18bc1b-b18d-483b-88da-a600e9255017
```
```sh
curl -H "Content-Type: application/json" http://localhost:4011/catalogues/api/v2/packages/9f18bc1b-b18d-483b-88da-a600e9255018
```

### Method POST:

To send a descriptor to the Catalogue you can use the next commands. These examples use `application/x-yaml` content type:

```sh
curl -X POST --data-binary @nsd_sample.yaml -H "Content-type:application/x-yaml" http://localhost:4011/catalogues/api/v2/network-services
```
```sh
curl -X POST --data-binary @vnfd_sample.yaml -H "Content-type:application/x-yaml" http://localhost:4011/catalogues/api/v2/vnfs
```
```sh
curl -X POST --data-binary @pd_sample.yaml -H "Content-type:application/x-yaml" http://localhost:4011/catalogues/api/v2/packages
```

### Method PUT:

To update a descriptor is similar to the POST method, but it is required that a older version of the descriptor is stored in the Catalogues. These examples use `application/x-yaml` content type:

```sh
curl -X POST --data-binary @nsd_sample.yaml -H "Content-type:application/x-yaml" http://localhost:4011/catalogues/api/v2/network-services
```
```sh
curl -X POST --data-binary @vnfd_sample.yaml -H "Content-type:application/x-yaml" http://localhost:4011/catalogues/api/v2/vnfs
```
```sh
curl -X POST --data-binary @pd_sample.yaml -H "Content-type:application/x-yaml" http://localhost:4011/catalogues/api/v2/packages
```

### Method DELETE:

To remove a descriptor by its ID

```sh
curl -X DELETE http://localhost:4011/catalogues/network-services/api/v2/9f18bc1b-b18d-483b-88da-a600e9255016
```
```sh
curl -X DELETE http://localhost:4011/catalogues/vnfs/api/v2/9f18bc1b-b18d-483b-88da-a600e9255017
```
```sh
curl -X DELETE http://localhost:4011/catalogues/packages/api/v2/9f18bc1b-b18d-483b-88da-a600e9255018
```

The API for SONATA packages (son-package) files works very similar to the API for the descriptors or records.

### Method GET:

To receive a list of stored packages the next commands are available. These examples use `application/json` and `application/zip` content type:

```sh
curl -H "Content-Type: application/json" http://localhost:4011/catalogues/api/v2/son-packages
```

To receive a package file

```sh
curl -H "Content-Type: application/zip" http://localhost:4011/catalogues/api/v2/son-packages/9f18bc1b-b18d-483b-88da-a600e9255000
```

### Method POST:

To send a package file

HTTP header 'Content-Type' must be set to 'application/zip'

HTTP header 'Content-Disposition' must be set to 'attachment; filename=```name_of_the_package```'

```sh
curl -X POST -H "Content-Type: application/zip" -H "Content-Disposition: attachment; filename=sonata_example.son" -F "@sonata-demo.son" "http://0.0.0.0:4011/catalogues/api/v2/son-packages"
```

### Method PUT:
This method is different to other PUT methods as it do not update the son-package binary data. Instead, this method allows to update the son-package attributes or meta-data. A example of usage:

```sh
curl -X POST -H "Content-Type: application/json" "http://localhost:4011/catalogues/api/v2/son-packages/9f18bc1b-b18d-483b-88da-a600e9255000?vendor=&name=&version="
```

### Method DELETE:

To remove a package file by its ID

```sh
curl -X DELETE http://localhost:4011/catalogues/api/v2/son-packages/9f18bc1b-b18d-483b-88da-a600e9255000
```
