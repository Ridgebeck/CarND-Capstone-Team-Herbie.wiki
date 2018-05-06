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



#### Troubleshootings
* AttributeError: 'module' object has no attribute 'mark_flag_as_required'  
If you get this message when trying to export the model, you need to upgrade your TL to 1.4.  
`pip install --upgrade tensorflow-gpu==1.4`