# Application Architecture
## Design
![](https://github.com/BenjaminBush/research/blob/master/architecture_brainstorm.PNG)
## Technologies
### Openstreet Map
 https://www.openstreetmap.org/#map=4/38.01/-95.84
 
Allows you to create a map of a city/region and import the polygon figures into SUMO simulator. 
### SUMO
 http://sumo.dlr.de/wiki/Simulation_of_Urban_MObility_-_Wiki

An advanced traffic simulator. Allows feedback control (stop lights, rerouting, etc.)
### Kafka
Apache pub-sub service to send data points in cloud application.
### Spark
Apache streaming platform. Allows lightning-fast cluster computing. 