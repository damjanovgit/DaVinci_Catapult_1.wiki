This chapter describes the mathematical calculation of target coordinates based on laser coordinates and the angle of rotation of certain stepper motors based on those coordinates.

# Intersection point

The picture below shows an imaginary coordinate system, in the center of which (0,0) the catapult is located. 

Point **$L_1$** $(x_1, y_1)$ represents the coordinates of the left laser, and point **$L_2$** $(x_2, y_2)$ represents the coordinates of the right laser. Point **T** represents the target that the catapult should hit, while **D** is the distance of the target from the catapult (coordinate origin). 

The line **$P_1$** represents the line that passes through the points **$L_1$** and **T** and it makes the angle **$-α_1$** with the $x$ axis. The line **$P_2$** represents the line that passes through the points **$L_2$** and **T** and it makes the angle **$α_2$** with the $x$ axis. 

![proracunmat](https://user-images.githubusercontent.com/116347913/227804497-0814d9c9-1a77-4fe7-b918-b69b48be0b40.png)

The algebraic equation $y = kx + n$ is the general one in coordinate geometry for a straight line.

Based on the equation of the line **$P_1$** it follows:

$y = kx + n$, $k=-tg(α_1)$

$y_1 = -tg(α_1)x + n$  $=>$  $n = y_1 + tg(α_1)x_1$

Based on the equation of the line **$P_2$** it follows:

$y = kx + n$, $k=tg(α_2)$

$y_2 = tg(α_2)x_2 + n$  $=>$  $n = y_2 - tg(α_2)x_2$

Based on the obtained equations, we get the intersection point when we equate these two equations.

$tg(α_2)x + y_2 - tg(α_2)x_2 = -tg(α_1)x + y_1 + tg(α_1)x_1$

$x(tg(α_2) + tg(α_1)) = y_1 - y_2 + tg(α_1)x_1 + tg(α_2)x_2$

Therefore we conclude:

**$x_t = \frac{y_1-y_2+tg(α_1)x_1+tg(α_2)x_2}{tg(α_1)+tg(α_2)}$**

**$y_t = tg(α_2)  \frac{y_1 - y_2 + tg(α_1)x_1 + tg(α_2)x_2}{tg(α_1) + tg(α_2)} + y_2 - tg(α_2)x_2$**

Where $x_t$ and $y_t$ represent the coordinates of the target (point **T**).

## The distance of the target from the catapult

Based on the mathematical calculation from the previous chapter, the distance of the target from the coordinate origin, i.e. the catapult, can be determined simply by applying the Pythagorean theorem.


$D = \sqrt{x_t^2 + y_t^2}$

# Projectile motion analysis

Given that this project is about the realization of a catapult, for this purpose we will use the basic equations of a projectile motion.

![projectileMotion](https://user-images.githubusercontent.com/116347913/228039109-73425d6c-035e-435a-bc7e-e952d0df494f.png)

In the previous chapter, we calculated the distance of the target from the catapult $D$, which in this case would represent the range of the projectile.

Projectile range is simply calculated using the following formula:

$D=\frac{v_0^2}{g}sin2α$

Therefore it follows:

$sin2α= \frac{gD}{v_0^2}$

$2α=arcsin\frac{gD}{v_0^2}$

$α=\frac{arcsin\frac{gD}{v_0^2}}{2}$

Where $v_0$ is the initial velocity of the object, $α$ is the angle of launch and $g$ is the acceleration of the Earth's gravity.

# Lever tightning angle

The angle of tightning of the firing lever was determined experimentally.
<img width="500x600" src=https://user-images.githubusercontent.com/116347913/234928424-265c4feb-73fd-404b-8b29-deb6e444fb40.jpg>


 
The picture below shows six points: $A(0.6, 0.6)$, $B(0.85, 0.73)$, $C(1.1, 0.87)$, $D(1.4, 1.22)$, $E(1.7, 1.57)$ and $F(2.3, 1.78)$, where the $x$ coordinate represents the distance in meters, and the $y$ coordinate represents the angle (in radians) by which the lever should be tilted before firing the cannon ball. The angle by which the lever will be stretched is calculated in relation to the distance of the target from the catapult. After determining the points, the interpolated function has the form: $y = 0.75x + 0.25$.  


![341762869_7041838239166734_8879709719309253733_n](https://user-images.githubusercontent.com/116347913/234929504-a90373ba-06cc-4b06-804a-213a11eb5aef.jpg)


# Implementation of mathematical functions in programming language C

For the software implementation of derived mathematical equations, it is necessary to initially create a structure that represents a point in the geometric plane, i.e. its coordinates. 

```
typedef struct coord{
    float x,y;
}COORD;
```

We will use the ```calculate_target_coords``` function to calculate the coordinates of the target $T(x_t,y_t)$. This function is implemented using equations for $x_t$ and $y_t$ from the first chapter.

```
void calculate_target_coords(COORD laser1_coord,float laser1_angle,COORD laser2_coord,float laser2_angle, COORD * target_coord)
{
    float x, y;
    x = laser1_coord.y - laser2_coord.y;
    x += tan(-laser1_angle)*laser1_coord.x;
    x+= tan(laser2_angle )* laser2_coord.x;
    x = x/(tan(laser2_angle)+tan(-laser1_angle));
    
    y = tan(laser2_angle)* x +laser2_coord.y - tan(laser2_angle)*laser2_coord.x;
    target_coord->x = x;
    target_coord->y = y;
}
``` 

To calculate the distance $D$ of the target from the catapult, we will use the ```calculate_distance``` function:
```
inline float calculate_distance(COORD target_coord)
{
    return sqrt(target_coord.x*target_coord.x + target_coord.y*target_coord.y);
}
```

For calculation of the launch angle $α$ we will use ```calculate_angle``` function, which is implemented using resulting equation from **Projectile motion analysis** chapter:

```
void calculate_angle(COORD target_coord,float speed, float * catapult_angle)
{
    float distance = calculate_distance(target_coord);
    *catapult_angle = asin(9.81*distance/(speed*speed))/2;
}
```
To calculate the angle that the line which passes through $T(x_t,y_t)$ and coordinate origin $(0,0)$ makes with the x axis, we will use the ```calculate_target_position_angle``` function:

```
float calculate_target_position_angle(COORD target_coord)
{
    float atan_tmp = atan(target_coord.y/target_coord.x);
    if(target_coord.x < 0){
        atan_tmp += 3.1415;
    }
    return atan_tmp;
}
```

Implementation of functions responsible for the calculation of the angle of tension of the lever based on the distance ```calculate_tight_angle```:

```
#ifdef LUT
double LUT_TIGHT[] ={0.6, 0.73, 0.87, 1.22, 1.57, 1.8};


static double calculate_tight_angle(double distance){
    if(distance < 0.6){
        return LUT_TIGHT[0]; 
    }
    else if(distance >=0.6 && distance < 0.75){
        return LUT_TIGHT[1];
    }
    else if(distance >=0.75 && distance < 1.0){
        return LUT_TIGHT[2];
    }
    else if(distance >=1.0 && distance < 1.2){
        return LUT_TIGHT[3];
    }
    else if(distance >=1.2 && distance < 1.5){
        return LUT_TIGHT[4];
    }
    else if(distance >=1.5 && distance < 2){
        return LUT_TIGHT[5];
    }
    else{
        return LUT_TIGHT[6];
    }
}
#else
static double calculate_tight_angle(double distance){
    double trsh= 2.0;
    double result;
    result = 0.75*distance +0.25;
    if(result >trsh)
        result = trsh;
    else if(result <0.5)
        result = 0.5;
    return result;
}
#endif
```

The declaration and implementation of these functions can be found in the sw/DaVinci.X folder.