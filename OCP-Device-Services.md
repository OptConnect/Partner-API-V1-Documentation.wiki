The OCP Device is the basic information for Gateway devices in the OCP system.  

This service provides data on Device records in the OCP application.  Device records are searchable by **id** which is the OCP identifier, by **mac** address, by **serial** number, or by **terminal** id. 

Access to Device data requires permissions set to view/modify the corresponding Customer record assigned to the Device.

### GET

#### GET  /v1/ocp/customers/{cid}/devices/ids

This service returns the list of Device ids associated with the Customer identified by the Customer Id (cid).


#### GET /v1/ocp/customers/{cid}/devices/{did}

This service returns the Device details associated with the Customer identified by the Customer Id (cid) and the Device identified by the Device Id (did).


#### GET  /v1/ocp/customers/{cid}/devices/mac/{mac} 

This service returns the Device details associated with the Customer identified by the Customer Id (cid) and the Device identified by the Device mac address (mac).


#### GET  /v1/ocp/customers/{cid}/devices/serial/{serial}

This service returns the Device details associated with the Customer identified by the Customer Id (cid) and the Device identified by the Device serial number (serial).


#### GET  /v1/ocp/customers/{cid}/devices/terminal/{terminal}

This service returns the Device details associated with the Customer identified by the Customer Id (cid) and the Device identified by the Device terminal id (terminal).


#### GET  /v1/ocp/customers/{cid}/devices/{did}/optreboot_client 

This service provides the ClientDevice record representing the hardware necessary to perform the OptReboot service.  If no ClientDevice is detected for the Device specified, empty Json will be returned.