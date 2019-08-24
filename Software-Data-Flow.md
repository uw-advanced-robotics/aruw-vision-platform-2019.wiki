Our application is comprised of four main "nodes", which talk to each other via ROS "topics". Block diagrams for the theoretical architecture can be found [here](https://github.com/uw-advanced-robotics/aruw-vision-platform-2019/wiki/Software-and-Hardware-Block-Diagrams). The node topology is shown in the diagram below.

![ROS Node connection diagram](https://github.com/WasabiFan/aruw-vision-platform-2019/wiki/images/nodes.png)

These nodes are connected by many independent topics, some of which are only used as configuration from outside sources and don't actually connect two distinct nodes. The topic connections are illustrated below. Not shown is the camera input, taken directly into the vision node via the USB video device, and the serial output produced by the serial node

![ROS Node and Topic diagram](https://github.com/WasabiFan/aruw-vision-platform-2019/wiki/images/topics-and-nodes.png)