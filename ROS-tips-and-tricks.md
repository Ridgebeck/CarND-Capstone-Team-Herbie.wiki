* You can use the command `rqt_graph`to plot a graph with all nodes and topics and you can visualize the relationship to each other (subscribers/publishers).

* You can use the command `rostopic echo /name_of_topic` for checking that your inputs and outputs are correct. If you run the command in a new terminal, make sure you run `source devel/setup.sh` before using the echo command.

* You can setup a new publisher for a simple topic for debugging your code. You can e.g. use a string topic such as `self.test = rospy.Publisher('/test', String, queue_size=1)` and then publish to it at any point in the program via `self.test.publish("My message here")`.