Welcome to the research wiki!

This is where I document my installation guides, how-to's, and other discoveries for my research project. 


How to implement traffic prediction?
- Need to train model offline, and then plug it in to Spark Streaming... hmmm


Good for understanding fundamentals of traffic theory: https://arxiv.org/pdf/physics/0507126.pdf

This is crucial for porting our pretrained Keras model into production: https://deeplearning4j.org/model-import-keras

We can save it as an h5 file, but beware of the scaler/preprocessing step, we might have to retransform the data/do some array manipulation once we load the model. 

Timestep: https://deeplearning4j.org/usingrnns#rnntimestep
