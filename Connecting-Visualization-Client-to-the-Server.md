# Connecting the client
The DroCo (visualization application) implements the following API for connecting to the server. When implementing a custom visualization client, the server provides the below-described services. A client must connect using websockets.

# Handshake
* Send a JSON message with the following structure:

  ```json
  {
     "type":"hello",
     "data":{
        "ctype":1
     }
  }
  ```
  
  where `ctype` is 1 for the visualization client (0 is for the drone).

* Receive a JSON message with the following structure:
  
  ```json
  {
     "type":"hello_resp",
     "data":{
        "client_id":"54a43cba"
     }
  }
  ```
  
  where `client_id` is an auto-generated unique 8-digit hex string, which the client needs to use as its unique ID in the following communication.


# Drone list request
* Request:
  ```json
  {
     "type":"drone_list"
  }
  ```
* Response:
  ```json
  {
     "type":"drone_list_resp",
     "data":[
        {
           "client_id":"53dc0001",
           "drone_name":"MavicPro",
           "serial":"12345"
        },
        {
           "client_id":"41f28cb6",
           "drone_name":"Phantom",
           "serial":"12345"
        }
     ]
  }
  ```
  where the `data` contains an array of drones that are currently connected to the server.
   
# Video stream request

# Data broadcast

# Flight data save request

# Video stream save request