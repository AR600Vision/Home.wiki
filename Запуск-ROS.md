Запуск осуществляется запуском `roscore`, а потом остальных нод через `roslaunch`.
Но может быть хитрая конфигурация запуска через `.launch`-файлы.

## Запуск RTAB-Map
[Гайд по запуску rtabmap на ROS](http://wiki.ros.org/rtabmap_ros/Tutorials/HandHeldMapping)

1. Подключить кинект
2. Запустить OpenNI: `roslaunch openni_launch openni.launch depth_registration:=true`
3. Запустить rtabmap: `roslaunch rtabmap_ros rgbd_mapping.launch rtabmap_args:="--delete_db_on_start"`