The following command shows how to start the API server for the son-catalogues-repositories:

```sh
rake start
```

or you can use docker-compose to bring it up:

```sh
docker-compose up
```

The Repositories' API allows the use of CRUD operations to send or retrieve records.
The available records include services records (NSR) and functions records (VNFR).
For testing the Repositories, you can use the 'curl' tool to send a request to the API. It is required to set the HTTP header 'Content-type' field to 'application/json' or 'application/x-yaml' according to your desired format.
Remember to set the IP address and port accordingly.

A complete list of the API endpoints and methods can be found in the [Repositories API](https://github.com/sonata-nfv/son-catalogue-repos/wiki/Repositories-API) section.

### Method GET:

To receive all instances you can use

```sh
 curl http://localhost:4011/records/nsr
```
```sh
 curl http://localhost:4011/records/vnfr
```

To receive an instance by its ID:

```sh
curl -X GET http://localhost:4011/records/nsr/9f18bc1b-b18d-483b-88da-a600e9255868
```
```sh
curl -X GET http://localhost:4011/records/vnfr/9f18bc1b-b18d-483b-88da-a600e9255016
```

### Method POST:

To send a record instance

```sh
curl -X POST --data-binary @test_nsr.yaml -H "Content-type:application/x-yaml" http://localhost:4011/records/nsr
```
```sh
curl -X POST --data-binary @test_vnfr.yaml -H "Content-type:application/x-yaml" http://localhost:4011/records/vnfr
```
