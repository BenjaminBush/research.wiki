Use the dfrouter to generate the map.rou.xml file we need
http://sumo.dlr.de/wiki/Simulation/Output/Induction_Loops_Detectors_(E1)
http://sumo.dlr.de/wiki/DFROUTER
http://sumo.dlr.de/wiki/Demand/Routes_from_Observation_Points

Flow File:
Requires 
*qPKW: The number of passenger cars that drove over the detector within this time period
*vPKW: The average speed of passenger cars that drove over the detector within this time period in km/h

We have access to vPKW from original download of PEMS Dataset, so we can convert this to km/h to satisfy that requirement. We also have average flow value. If we define flow as q = kv, where k is the number of passenger cars that drove over the detector within this time period, then we can calculate the appropriate value of k. Jupyter notebooks, here I come...