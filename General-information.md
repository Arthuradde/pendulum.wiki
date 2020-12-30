## Description

This project's objective is to modelize and display the oscillations of several simple pendulums under the effect of a random wind.
Each pendulum is simulated on a distinct server that can be accessed by the client through a REST API.
This API allow the client to set the parameters of the pendulum, to start and pause the simulation, and to fetch the information about the pendulum position.


## Technologies

The server is a NodeJS application with an Express framework. It has been developped on windows 10 with nodeJS v14.15.3.

The client is an HTML page with css styling and javascript script. It has been developped on Mozilla firefox 83.0 and tested on Edge 87.0, and displayed on 15" screens.

## Structure
  * `server` Server module
      * `pendulum.js` Entry point of the server
      * `simulation.js` Module managing the position and physics of the pendulum
      * `launch.bat` Windows script to manage the servers
      * `node_modules``package.json``package-lock.json` Files of the base nodeJS application

  * `client` Client module
      * `index.html` Client page
      * `style.css` Style sheet of the web page
      * `scripts.js` Scripts of the client

## Usage

### Server

The nodeJS server can be launched via the command line with `node pendulum.js [port]`, with a default value of 8080 for the port.

On windows, the launch.bat script can be used to launch five servers on ports 8081 to 8085. You can then Interact further with the script to shut the servers down.

### Client 

The index.html page can be opened in any web browser.

## Network information

The default configuration of the application uses the ports 8081 to 8085 of the local address (127.0.0.1) for communication.
The port of the servers can be changed with command line argument, and the target host and posts used by the client are displayed on top of the scripts.js file