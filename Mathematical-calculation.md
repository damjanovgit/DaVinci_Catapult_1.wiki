This chapter describes the mathematical calculation of target coordinates based on laser coordinates.

# Intersection point

The picture below shows an imaginary coordinate system, in the center of which (0,0) the catapult is located. 

Point **L1** (x1, y1) represents the coordinates of the left laser, and point **L2** (x2, y2) represents the coordinates of the right laser. Point **T** represents the target that the catapult should hit, while **D** is the distance of the target from the catapult (coordinate origin). 

The line **P1** represents the line that passes through the points **L1** and **T** and it makes the angle **-α1** with the x axis. The line **P2** represents the line that passes through the points **L2** and **T** and it makes the angle **α2** with the x axis. 

![proracunmat](https://user-images.githubusercontent.com/116347913/227804497-0814d9c9-1a77-4fe7-b918-b69b48be0b40.png)

The algebraic equation y = kx + n is the general one in coordinate geometry for a straight line.

Based on the equation of the line **P1** it follows:

$y = kx + n$, $k=-tg(α1)$
$y1 = -tg(α1)x + n$  =>  $n = y1 + tg(α1)x1$

Based on the equation of the line **P2** it follows:

$y = kx + n$, $k=tg(α2)$
$y2 = tg(α2)x2 + n$  =>  $n = y2 - tg(α2)x2$

Based on the obtained equations, we get the intersection point when we equate these two equations.

$tg(α2)x + y2 - tg(α2)x2 = -tg(α1)x + y1 + tg(α1)x1$

$x(tg(α2) + tg(α1)) = y1 - y2 + tg(α1)x1 + tg(α2)x2$

Therefore we conclude:

**$xt = \frac{y1-y2+tg(α1)x1+tg(α2)x2}{tg(α1)+tg(α2)}$**

**$yt = tg(α2)  \frac{y1 - y2 + tg(α1)x1 + tg(α2)x2}{tg(α1) + tg(α2)} + y2 - tg(α2)x2$**

Where xt and yt represent the coordinates of the target (point **T**).

# The distance of the target from the catapult

Based on the mathematical calculation from the previous chapter, the distance of the target from the coordinate origin, i.e. the catapult, can be determined simply by applying the Pythagorean theorem.


D = $\sqrt{xt^2 + yt^2}$

