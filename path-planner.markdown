## Description
Receives goal points by [path_control](path_control) or directly by some high level node and finds a path on the map to this point. The map has to be provided by some external node!

## Parameters
| Name | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| ~target_topic | string | /move_base_simple/goal | Topic to subscribe for goal points. |
| ~use_map_topic | bool | false | If false, use service to request map, otherwise subscribe map topic. |
| ~map_topic | string | /map | Name of the topic, that provides the map (only used if use_map_topic=true). |
| ~map_service | string | /dynamic_map | Name of the service, that provides the map (only used if use_map_topic=false). |
| ~base_frame | string | /base_link | Name of the robot frame. |

## Topics
### subscribes
| Name | Type | Description |
| -------- | -------- | ---------------- |
| param: ~target_topic | geometry_msgs::PoseStamped | Goal pose |
| param: ~map_topic | nav_msgs::OccupancyGrid | Map |

### publishes
| Name | Type | Description |
| -------- | -------- | ---------------- |
| /path | nav_msgs::Path | The final (refined) path |
| /path_raw | nav_msgs::Path | Raw, unrefined path |