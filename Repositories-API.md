This section describes the RESTful APIs of the SP Repositories:

### NS Instance Repository REST API

URI | HTTP Method | Description | Response code(s)
------------------ | -------- | --------------------------------- | -------
/records/nsr | GET | REST API Structure and Capability Discovery for /records/nsr/ | Ok (200)  
/records/nsr/ns-instances | GET | List all NSR instances in JSON format. It supports pagination with the offset (default value zero) and limit (default value ten) parameters. If any NS instance exists, it returns an error | Ok (200),  Not Found (404) 
/records/nsr/ns-instances/:uuid | GET | List specific NSR instance information in JSON format. If the NS instance doesn't exist it returns an error | Ok (200), Not Found (404)    
/records/nsr/ns-instances | POST | Submit a new NSR instance. The content type have to be a JSON. It returns the NSR, also in JSON. If the JSON have schema mismatch then it returns an error. If the UUID exists then it returns an error. If the content type isn't a JSON it returns an error. If the payload is a bad formated JSON it return an error | Ok (200), Unprocessable Entity (422), Conflict (409), Unsupported Media Type (415), Bad Request (400)
 
/records/nsr/nsr-instances/:uuid | PUT |  Update a NSR instance. The content type have to be a JSON. It returns the updated NSR. | Ok (200)  
  If the UUID doesn't exist it returns an error.  Not Found (404)  
  If the content type isn't a JSON it returns an error  Unsupported Media Type (415)  
  If the new UUID exists then it returns an error.  Conflict (409)  
  If the JSON have schema mismatch then it returns an error.  Unprocessable Entity (422)  
/records/nsr/ns-instances/:uuid  DELETE  Delete a NSR instance. It returns the NSR  Ok (200)  
  If the UUID doesn't exists then it returns an error.  Not Found (404)


### VNF Instance Repository REST API

URI | HTTP Method | Description | Response code(s)
------------------ | -------- | --------------------------------- | -------
/records/vnfr/ | GET | REST API Structure and Capability Discovery for /records/vnfr/ | Ok (200)  
/records/vnfr/vnf-instances | GET | List all VNF instances in JSON format | Ok (200), Error Establishing a Database Connection (500)  
/records/vnfr/vnf-instances?output=YAML | GET | List all VNF instances in YAML format | Ok (200), Error Establishing a Database Connection (500)  
/records/vnfr/vnf-instances/:id | GET | List specific VNF instance information in JSON format | Ok (200), Not Found (404)  
/records/vnfr/vnf-instances/:id?output=YAML | GET | List specific VNF instance information in YAML format | Ok (200), Not Found (404)  
/records/vnfr/vnf-instances | POST | Create a new VNF instance | Ok (200), Parsing error (400), Duplicated ID (400), Unsupported Media Type (415)  
/records/vnfr/vnf-instances/:id | PUT | Update a VNF instance | Ok (200), Parsing error (400), Duplicated ID (400), Unsupported Media Type (415)  
/records/vnfr/vnf-instances/:id | DELETE | Delete a VNF instance | Ok (200), Not Found (404)  

