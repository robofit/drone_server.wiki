# Connecting the drone
Connect to the server from the drone control app using websocket. See the example of DJI Android streaming app or sample Python client script.

# Handshake
* Send a JSON message with the following structure:

  ```json
  {
     "type":"hello",
     "data":{
        "ctype":0,
        "drone_name":"MavicPro",
        "serial":"12345"
     }
  }
  ```
  
  where `ctype` is 0 for the drone, or 1 for the visualization client, `drone_name` is the type of the drone (e.g. MavicPro, Phantom, Matrice, etc.), and `serial` is the drone serial number (optional parameter).

* Receive a JSON message with the following structure:
  
  ```json
  {
     "type":"hello_resp",
     "data":{
        "ClientID":"41f28cb6",
        "rtmp_url":""
     }
  }
  ```
  
  where `ClientID` is an auto-generated unique 8-digit hex string and `rtmp_url` is the assigned URL of the RTMP stream the server has opened for the drone.

# Data broadcast
After the handshake, the drone can start broadcasting its flight data. The JSON message is expected to have the following structure:

```json
{
   "type":"data_broadcast",
   "data":{
      "ClientID":"41f28cb6",
      "Altitude":234.6,
      "GPS":{
         "Latitude":49.24031521243185,
         "Longitude":16.613207555321484
      },
      "AircraftOrientation":{
         "Pitch":-4.0,
         "Roll":-1.2,
         "Yaw":81.2,
         "Compass":81.2
      },
      "AircraftVelocity":{
         "VelocityX":0.1,
         "VelocityY":1.0,
         "VelocityZ":0.1
      },
      "GimbalOrientation":{
         "Pitch":0.0,
         "Roll":0.0,
         "Yaw":81.1,
         "YawRelative":0.0
      },
      "TimeStamp":"2023-04-05T14:45:06.843+02:00"
   }
}
```

where the `ClientID` needs to be the same ID assigned in the handshake phase. To visualize the drone in the DroCo client, the mandatory data are `Altitude`, `GPS`, and `AircraftOrientation`.