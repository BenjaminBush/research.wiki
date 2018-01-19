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

# Traffic Control Ideas
Use predefined traffic control algo's to flip lights/reroute public transport/ variable speed signs
Each car could have a source and dest. Initially create route r. Have route modify in real-time.

# Datasets
Most datasets aren't really real-time. For example, the NYC traffic dataset frequently has ~10-20 entries at a given timestamp (10:34:21), and then no more entries for another 20 seconds. Almost like micro batches. 

Can we just accelerate the timing in these datasets to make them seem real-time?

https://www.waze.com/ccp
http://iot.ee.surrey.ac.uk:8080/datasets.html
http://data.beta.nyc/dataset/nyc-real-time-traffic-speed-data-feed-archived
