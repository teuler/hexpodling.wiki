## Body

The following image shows the body of the robot, highlighting the additions compared to the original [Vorpal](https://vorpalrobotics.com/wiki/index.php/Vorpal_The_Hexapod_Assembly_Instructions#3D_Printing_the_Plastic_Parts) part. 

First, additional shafts (grey) were added for the cables of the third set of servos. Next, to fix the servos better to the base plate of the robot, stops (orange) were added. Finally, to allow to use real ball-bearings, axes (green) were added.

<p align="center">
  <img width="720" src="https://github.com/teuler/hexbotling/blob/master/pictures/base_new_parts_highlighted.png"></img>
</p>

## Legs

All leg parts were modified compared to the original Vorpal - mainly to allow for a 3rd degree of freedom, but also to be able to use real ball-bearings at the joints (for details, see below).

<p align="center">
  <img width="720" src="https://github.com/teuler/hexbotling/blob/master/pictures/3dof_leg_2.png"></img>
</p>

### Coxa (hip)
The coxa servos are those from the original Vorpal; these are Tower Pro [MG90S mini servos](https://www.towerpro.com.tw/product/mg90s-3/). As these servos displayed "hunting" behaviour, rubber o-rings were added as described [here](https://vorpalrobotics.com/wiki/index.php/Tower_Pro_MG90S_Vs._Clones#Servo_.22Hunting.22).

`hinge_v1.stl`, `hinge_v1_alternative.stl`   

### Femur (upper leg) 
For the upper leg, the original servos sort of worked but they have clearly a problem carrying the weight of the body. They can be replaced, for instance, with Savöx [SH-0255MG mini servos](https://www.savox-shop.com/de/savoex-sh-0255mg-servo.html)). These are more expensive but provide ~30% more torque (31 Ncm instead of 21 Ncm at 4.8 V). With this modification, the robot now walks robustly.

`femur_v1.stl`  

### Tibia (lower leg including foot)
Finally, the tibia servors are [MG90S mini servos](https://www.towerpro.com.tw/product/mg90s-3/) as those used for the coxa.

`tibea_v1.stl`, `tibea_v1_alternative.stl`  

