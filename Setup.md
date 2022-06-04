# Setup Guide
## Requirements
To use this application, you need the following software:
* Java 16 (Latest LTS release as of June 2022)
* OBS
* OBS-Websocket (https://obsproject.com/forum/resources/obs-websocket-remote-control-obs-studio-from-websockets.466/)

You also need to know how to edit JSON files.

## Instructions
After installing the dependencies, you can run the application in a terminal. It will likely close since it didn't connect to the OBS WebSocket.

Open the obs.json file, and start editing settings. 
* The address is the websocket address, likely to be "ws://localhost:4444".
* WebSocket password is your password to access your websocket, if you set it to password protected.
* Password protected indicates if your websocket is password protected.
* Custom sources are where you add your sources that the application will replace placeholders in. Here is an example configuration file:
`  "customSources" : [ {
    "sourceName" : "Rating",
    "text" : "%overtrack_rating%/%overtrack_peak_rating%"
  },
  {
    "sourceName" : "Record",
    "text" : "%overtrack_record%"
  },
  {
    "sourceName" : "LastMatch",
    "text" : "%overtrack_last_match%"
  }]`
After that, starting the application should work.

## Plugins
You probably want to install plugins since the default installation contains no placeholders of its own.
The only official plugin by now is OverTrack, which you can download for free.

To install plugins, simply drop them in the plugins folder. If they need configuration, they'll create a folder there too.