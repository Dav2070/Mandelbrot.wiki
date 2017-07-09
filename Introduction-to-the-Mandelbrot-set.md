The Mandelbrot set consists of complex numbers. It is drawn on a coordinate system with the real part on the x-axis and the imaginary part on the y-axis.
Each point on the complex plane can be checked with the following formula, if it belongs to the Mandelbrot set:\
![zn=zn^2+c](https://wikimedia.org/api/rest_v1/media/math/render/svg/ea17613cecf92dbe8bb5f464a3862b08678ecd08)
\
z is a complex number and c is the point we want to iterate. Iterate means that the formula is applied to the point, so that a list of complex numbers is generated. With this list, we can determine whether the point lies within the Mandelbrot set.
\
\
#### Example 1:
We take the point z₀ = -0.5 + 0.5i. To determine whether or not the point belongs to the Mandelbrot set, we can use the formula:

    z₁ = (-0.5+0.5i)² + (-0.5+0.5i)       = -0.119 + 0.219i\
    z₂ = (-0.119 + 0.219i)² + (-0.5+0.5i) = -0.534 + 0.447i\
    z₃ = (-0.534 + 0.447i)² + (-0.5+0.5i) = -0.415 + 0.022i\
    ...

We repeat this until a structure becomes recognizable. After 10000 iterations the list looks as following:

    z₉₉₉₈ = -0.408 + + 0.275i\
    z₉₉₉₉ = -0.408 + + 0.275i\
    z₁₀₀₀₀ = -0.408 + + 0.275i\
    ...

Now we can see that after a high number of iterations the value is always the same. This means, this point is part of the Mandelbrot set. We could also say that the point (-0.5|0.5i) is _convergent_.