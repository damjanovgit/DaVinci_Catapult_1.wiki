This chapter describes the mathematical calculation of target coordinates based on laser coordinates.

# Intersection point

The picture below shows an imaginary coordinate system, in the center of which (0,0) the catapult is located. 

Point **$L_1$** $(x_1, y_1)$ represents the coordinates of the left laser, and point **$L_2$** $(x_2, y_2)$ represents the coordinates of the right laser. Point **T** represents the target that the catapult should hit, while **D** is the distance of the target from the catapult (coordinate origin). 

The line **$P_1$** represents the line that passes through the points **$L_1$** and **T** and it makes the angle **$-α_1$** with the x axis. The line **$P_2$** represents the line that passes through the points **$L_2$** and **T** and it makes the angle **$α_2$** with the x axis. 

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

Given that this project is about the realization of a catapult, for this purpose we will use the basic equations of an projectile motion.

![projectileMotion](https://user-images.githubusercontent.com/116347913/228039109-73425d6c-035e-435a-bc7e-e952d0df494f.png)

In the previous chapter, we calculated the distance of the target from the catapult $D$, which in this case would represent the range of the projectile.

Projectile range is simply calculated using the following formula:

$D=\frac{v_0^2}{g}sin2α$

Therefore it follows:

$sin2α= \frac{gD}{v_0^2}$

$2α=arcsin\frac{gD}{v_0^2}$

$α=\frac{arcsin\frac{gD}{v_0^2}}{2}$

Where $v_0$ is the initial velocity of the object, $α$ is the angle of launch and $g$ is the acceleration of the earth's gravity.