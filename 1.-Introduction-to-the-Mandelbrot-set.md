![The Mandelbrot set](https://www.informatik.uni-leipzig.de/~meiler/Schuelerseiten.dir/DPlotzki/bilder/mdbkoord.gif)

The Mandelbrot set consists of complex numbers. It is drawn on a coordinate system with the real part on the x-axis and the imaginary part on the y-axis.
Each point on the complex plane can be checked with the following formula, if it belongs to the Mandelbrot set:\
![zn=zn^2+c](https://wikimedia.org/api/rest_v1/media/math/render/svg/ea17613cecf92dbe8bb5f464a3862b08678ecd08)
\
z is a complex number and c is the point we want to iterate. Iterate means that the formula is applied to the point, so that a list of complex numbers is generated. With this list, we can determine whether the point lies within the Mandelbrot set.
\
#### Example 1:
We take the point z₀ = -0.5 + 0.5i. To determine whether or not the point belongs to the Mandelbrot set, we can use the formula:

    z₁ = (-0.5+0.5i)² + (-0.5+0.5i)       = -0.119 + 0.219i
    z₂ = (-0.119 + 0.219i)² + (-0.5+0.5i) = -0.534 + 0.447i
    z₃ = (-0.534 + 0.447i)² + (-0.5+0.5i) = -0.415 + 0.022i
    ...

We repeat this until a structure becomes recognizable. After 10000 iterations the list looks as following:

    z₉₉₉₈ = -0.408 + + 0.275i
    z₉₉₉₉ = -0.408 + + 0.275i
    z₁₀₀₀₀ = -0.408 + + 0.275i
    ...

Now we can see that after a high number of iterations the value is always the same. This means, this point is part of the Mandelbrot set. We could also say that the point (-0.5|0.5i) is _convergent_.

#### Example 2:
Now we take the point (-1.2|0.1i). After 10000 iterations the following list is generated:

    z₉₉₉₅ = 0.175 - 0.074i
    z₉₉₉₆ = -1.175 + 0.074i
    z₉₉₉₇ = 0.175 - 0.074i
    z₉₉₉₈ = -1.175 + 0.074i
    z₉₉₉₉ = 0.175 - 0.074i

We can see that the generated list 'jumps' between two points.\
This point is also convergent. But in contrast to the first example this point jumps between two different complex numbers. We could say that this point has the _periodicity_ 2. The point of the first exmaple has the periodicity 1 because it jumps on one point. The topic periodicity will be handled in the appropriate chapter.

#### Example 3:
Let's take the point (1|1i). We get the following list:

    z₁ = 1 + 3i
    z₂ = -7 + 7i
    ...
    z₉ = 1.127 × 10¹²⁷ + 8.687×10¹²⁶
    z¹⁰ = 5.168 × 10²⁵³ + 1.959×10²⁵⁴i

In this case the value of the points in the list are rising very fast. The points tend towards infinity. The list also doesn't jump between certain points, so the point doesn't belong to the Mandelbrot set. We could also say the point is _divergent_.

#### Example 4:
Let's take the point (-1.45|0i) in this last example. We generate following list:

    z₉₉₉₇ = 0,647765769298884 + 0i
    z₉₉₉₈ = -1,03039950812463 + 0i
    z₉₉₉₉ = -0,38827685365653 + 0i
    ...

In this case the points jump between all sorts of values, but the list doesn't go towards infinity. This list behaves _chaotic_, or the periodicity is too high to be determined.\
\
To draw the Mandelbrot set in a coordinate system, we have to iterate each point in the complex plane. If a point converges, it will be drawn black, because it belongs to the Mandelbrot set. If a point is divergent, it will be drawn white. When we do this for enough points in the complex plane, we can see a image similar to the image at the top of the page.\
In this example, we iterate the points 10000 times, which is plenty. The more iterations we do, the more accurate the image will be. But a high number of iterations can take a lot of computing time, so that generating an accurate graphical presentation can take quite a bit of time.