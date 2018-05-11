#### Example of traffic light classification:

https://github.com/alex-lechner/Traffic-Light-Classification

#### Possible data sets:

* Bosch Small Traffic Lights Dataset
* LaRA Traffic Lights Recognition Dataset
* LISA Traffic Light Dataset
* Udacity's ROSbag file from Carla

#### Configuration
Check `ros/src/tl_detector/sim_traffic_light_config.yaml` or `site_traffic_light_config.yaml`

#### Model
Path: `ros/src/tl_detector/light_classification/model`.  
Which model to use is configured in the yaml files.

#### train with AWS: 
* please make sure it has enough graphic memory for training. you can use p2.xlarge, g3 4x large has better GPU performance, but only have 8G graphic memory. 
* 


#### Troubleshootings
* AttributeError: 'module' object has no attribute 'mark_flag_as_required'  
If you get this message when trying to export the model, you need to upgrade your TL to 1.4.  
`pip install --upgrade tensorflow-gpu==1.4`