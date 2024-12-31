Compared to the original [Vorpal](https://vorpalrobotics.com/wiki/index.php) parts, a few modifications were made. These modifications are described in the following. For `.STL` files of these parts, see [here](https://github.com/teuler/hexpodling/tree/master/printed_parts).

## Body
[<img align="right" src="https://github.com/teuler/hexpodling/blob/master/pictures/base_new_parts_highlighted.png" alt="Drawing" width="360"/>](https://github.com/teuler/hexpodling/blob/master/pictures/base.png)  

[<img align="right" src="https://github.com/teuler/hexpodling/blob/master/pictures/figure_1.jpg" alt="Drawing" width="360"/>](https://github.com/teuler/hexpodling/blob/master/pictures/figure_1.jpg)

* [`base_v5.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/base_v5.stl)  
  Body of the robot. Changes from the original:  
  * Improved holders for the hip servos inside the body (orange)
  * Axes to hold ball-bearings for hip servos (green)
  * Shafts (gray) for a 3rd set of servo cables, because in the 3DOF version three servos per leg are needed 
* [`lid_v1.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/lid_v1.stl)    
  "Lid" for body with space for battery and mounts for electronics caddy (new)
* [`electronic_caddy_v2.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/electronics_caddy_v2.stl)  
  Caddy for the robot's electronics boards (new)

The pictures on the right illustrate the changes: Improved fixation of servo motor inside the body (_left_), axis with ball-bearing and additional shaft for cable of third servo per leg (_centre_), and servo axis with o-rings at the bottom of the body (_right_).

## Legs

[<img align="right" src="https://github.com/teuler/hexpodling/blob/master/pictures/3dof_leg_2a.png" alt="Drawing" width="360"/>](https://github.com/teuler/hexpodling/blob/master/pictures/3dof_leg_2a.png) 
[<img align="right" src="https://github.com/teuler/hexpodling/blob/master/pictures/IMG_6966.jpg" alt="Drawing" width="360"/>](https://github.com/teuler/hexpodling/blob/master/pictures/IMG_6966.jpg)

All leg parts were modified compared to the original Vorpal - mainly to allow for a 3rd degree of freedom, but also to be able to use real ball-bearings at the joints (for details, see below).

### Coxa (hip)

The coxa servos are those from the original Vorpal; these are Tower Pro [MG90S mini servos](https://www.towerpro.com.tw/product/mg90s-3/). As these servos displayed "hunting" behaviour, rubber o-rings were added as described [here](https://vorpalrobotics.com/wiki/index.php/Tower_Pro_MG90S_Vs._Clones#Servo_.22Hunting.22). One coxa requires two hinges. 

* [`hinge_v1.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/hinge_v1.stl), [`hinge_v1_alternative.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/hinge_v1_alternative.stl)  
  The following changes were made:
  * Space for ball-bearing
  * Hole to fix two hinges with an M3 screw.
  * Alternative with a smaller hole to fix horn of mini servos with M2.0 screws 
    (e.g. [SH-0255MG](https://www.savox-shop.com/de/savoex-sh-0255mg-servo.html))

### Femur (upper leg) 

This is the new (third) segment of the 3DOF leg. For this upper leg, the original servos sort of worked but they have clearly a problem carrying the weight of the body. They can be replaced, for instance, with Savöx [SH-0255MG mini servos](https://www.savox-shop.com/de/savoex-sh-0255mg-servo.html)). These are more expensive but provide ~30% more torque (31 Ncm instead of 21 Ncm at 4.8 V). With this modification, the robot now walks robustly.

* [`femur_v1.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/femur_v1.stl)

### Tibea (lower leg)

The tibia servos are [MG90S mini servos](https://www.towerpro.com.tw/product/mg90s-3/) as those used for the coxa.

* [`tibea_v1.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/tibea_v1.stl), [`tibea_v1_alternative.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/tibea_v1_alternative.stl)  
  Changes from the original:
  * Less angled than original (for 3DOF legs)
  * Axis to hold ball-bearing
  * Holes to fix the servo with screws
  * Alternative version for clones of the [MG90S mini servo](https://www.towerpro.com.tw/product/mg90s-3/)

### Foot

* [`foot.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/foot.stl)  
  Note that the foot needs to be printed from flexibel filament (e.g. TPU)

The lower picture on the right shows a finished 3DOF leg (without the foot part.)

## Other parts

* [`switch_adapter.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/switch_adapter.stl)   
  Adapter for power switch (original)
* [`LED_holder.stl`](https://github.com/teuler/hexpodling/blob/master/printed_parts/LED_holder.stl)    
  Fits a 3-mm LED into one of the holes of the base

Continue to [Electronics](https://github.com/teuler/hexpodling/wiki/Electronics) ...