# Установка и настройка софта
Базовая информация по установке и настройки необходимого софта

## ROS
Используется `ROS Indigo` на Ubuntu (13.10, 14.04).

[Официальный гайд по установке](http://wiki.ros.org/indigo/Installation/Ubuntu)

## Настройка
После установки ROS для корректной работы его надо настроить: [Настройка окружения ROS](https://github.com/AR600Vision/robot_vision_home/wiki/Настройка-окружения-ROS)


## Установка пакетов
После настройки надо поставить требуемые пакеты: [Установка требуемых пакетов](https://github.com/AR600Vision/robot_vision_home/wiki/Установка-требуемых-пакетов)

## Запуск
### RTAB-Map
[Гайд по запуску rtabmap на ROS](http://wiki.ros.org/rtabmap_ros/Tutorials/HandHeldMapping)

1. Подключить кинект
2. Запустить OpenNI: `roslaunch openni_launch openni.launch depth_registration:=true`
3. Запустить rtabmap: `roslaunch rtabmap_ros rgbd_mapping.launch rtabmap_args:="--delete_db_on_start"`
