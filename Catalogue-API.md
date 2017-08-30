This section describes the RESTful API of the SP Catalogue:

URI | HTTP Method | Description | Response code(s)
------------------ | -------- | --------------------------------- | -------
/catalogues/api/v2/network-services | GET | List all the available NSDs  | Ok (200), Not Found (404), Unsupported Media Type (415)
/catalogues/api/v2/network-services | POST | Store a NSD in the Catalogue | Created (201), Not Found (404), Unsupported Media Type (415)
/catalogues/api/v2/network-services? | PUT | Update a NSD using the naming trio, i.e., name, vendor, & version | Ok (200), Not found (404), Unsupported Media Type (415)
/catalogues/api/v2/network-services? | DELETE | Delete a NSD using the naming trio, i.e., name, vendor, & version | Ok (200), Not found (404), Unsupported Media Type (415)
/catalogues/api/v2/network-services?status=:status | GET | List all NSDs with status ''active'' or ''inactive'' | Ok (200)
/catalogues/api/v2/network-services?version=last | GET | List only the last version for all NSDs | Ok (200)
/catalogues/api/v2/network-services/:id | GET | List a NSD using the UUID | Ok (200), Not Found (404), Unsupported Media Type (415)
/catalogues/api/v2/network-services/:id | PUT | Update a NSD using the UUID | Ok (200), Not Found (404), Unsupported Media Type (415)
/catalogues/api/v2/network-services/:id | DELETE | Delete a NSD using the UUID | Ok (200), Not Found (404), Unsupported Media Type (415)
/catalogues/api/v2/network-services/:id?status=:new_status | PUT | Set status of a NSD using the UUID | Ok (200), Not Found (404), Unsupported Media Type (415)

| /catalogues/vnfs
| GET, POST
| List all the available VNFDs or store a NSD in the SP Catalogues.
| Ok (200), Not Found (404), Unsupported Media Type (415)
|- 
| /catalogues/vnfs
| GET, PUT, DELETE
| List, update, or delete a VNFD using the naming trio, i.e., name, vendor, & version.
| Ok (200), Unsupported Media Type (415)
|- 
| /catalogues/vnfs?status=:status
| GET
| List all VNFDs with a given <code>status</code>. 
| Ok (200)
|-
| /catalogues/vnfs?version=last
| GET
| List only the last version for all VNFDs. 
| Ok (200)
|-
| /catalogues/vnfs/:id
| GET, PUT, DELETE
| List, update, or delete a VNFD using the UUID. 
| Ok (200), Not Found (404), Unsupported Media Type (415)
|-
| /catalogues/vnfs/:id?status=:new_status
| PUT
| Set status of a VNFD using the UUID. 
| Ok (200), Not Found (404), Unsupported Media Type (415)
|-
| /catalogues/packages
| GET, POST
| List all the available package descriptors or store a package in the SP Catalogues.
| Ok (200), Not Found (404), Unsupported Media Type (415)
|- 
| /catalogues/packages
| GET, PUT, DELETE
| List, update, or delete a package descriptor using the naming triplet, i.e., name, vendor, & version -- see [[D31_Appx_son_schema]].
| Ok (200), Unsupported Media Type (415)
|- 
| /catalogues/packages?status=:status 
| GET
| List all packages with status ''active'' or ''inactive''. 
| Ok (200)
|-
| /catalogues/packages?version=last 
| GET
| List only the last version for all packages. 
| Ok (200)
|-
| /catalogues/packages/:id
| GET, PUT, DELETE
| List, update, or delete a package descriptor using the UUID. 
| Ok (200), Not Found (404), Unsupported Media Type (415)
|-
| /catalogues/packages/:id?status= :new_status 
| PUT
| Set status of a package using the UUID. 
| Ok (200), Not Found (404), Unsupported Media Type (415)
|-
| /catalogues/zip-packages/:id 
| GET
| List a particular network service package (ZIP file) using the UUID. 
| Ok (200), Not Found (404)
|-
| /catalogues/zip-packages
| POST
| Store a new network service package (ZIP file). 
| Ok (200), Unsupported Media Type (415)
|}


Uri 

Method 

Description 

Returned code(s) 

/catalogues/network-services  GET, POST  List all the available NSDs or store a NSD in the SP Catalogues.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/network-services  GET, PUT, DELETE  List, update, or delete a NSD using the naming trio, i.e., name, vendor, & version.  Ok (200), Unsupported Media Type (415)  
/catalogues/network-services?status=:status  GET  List all NSDs with status active or inactive.  Ok (200)  
/catalogues/network-services?version=last  GET  List only the last version for all NSDs.  Ok (200)  
/catalogues/network-services/:id  GET, PUT, DELETE  List, update, or delete a NSD using the UUID.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/network-services/:id?status=:new_status  PUT  Set status of a NSD using the UUID.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/vnfs  GET, POST  List all the available VNFDs or store a NSD in the SP Catalogues.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/vnfs  GET, PUT, DELETE  List, update, or delete a VNFD using the naming trio, i.e., name, vendor, & version.  Ok (200), Unsupported Media Type (415)  
/catalogues/vnfs?status=:status  GET  List all VNFDs with a given status.  Ok (200)  
/catalogues/vnfs?version=last  GET  List only the last version for all VNFDs.  Ok (200)  
/catalogues/vnfs/:id  GET, PUT, DELETE  List, update, or delete a VNFD using the UUID.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/vnfs/:id?status=:new_status  PUT  Set status of a VNFD using the UUID.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/packages  GET, POST  List all the available package descriptors or store a package in the SP Catalogues.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/packages  GET, PUT, DELETE  List, update, or delete a package descriptor using the naming triplet, i.e., name, vendor, & version -- see D31_Appx_son_schema.  Ok (200), Unsupported Media Type (415)  
/catalogues/packages?status=:status  GET  List all packages with status active or inactive.  Ok (200)  
/catalogues/packages?version=last  GET  List only the last version for all packages.  Ok (200)  
/catalogues/packages/:id  GET, PUT, DELETE  List, update, or delete a package descriptor using the UUID.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/packages/:id?status= :new_status  PUT  Set status of a package using the UUID.  Ok (200), Not Found (404), Unsupported Media Type (415)  
/catalogues/zip-packages/:id  GET  List a particular network service package (ZIP file) using the UUID.  Ok (200), Not Found (404)  
/catalogues/zip-packages  POST  Store a new network service package (ZIP file).  Ok (200), Unsupported Media Type (415)  
