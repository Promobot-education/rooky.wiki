Работа с манипулятором возможна в двух режимах: в симуляции и с подключенным устройством 


## Работа в симуляции

1.Запустить launch файл:

```bash
roslaunch promobot_control start_simulation.launch
```

2.Откроется окно симуляции манипулятора в **Gazebo** а также окно "ноды" **rqt_joint_trajectory_controller** для управления суставами манипулятора.

3.Запуск примера для управления суставами:

```bash
/rooky/ros/
python joints.py
```

## Работа c реальным устройством

1.Подключить манипулятор к ПК

2.Запустить launch файлы:

```bash
roslaunch promobot_description robot_model.launch
roslaunch promobot_control promobot_hardware.launch
```

3.Запуск примера для управления суставами:

```bash
/rooky/ros/
python joints.py
```



