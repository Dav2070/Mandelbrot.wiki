In the introduction we saw that the values in the list of the iterated points can jump between certain points. On this behaviour we can determine the periodicity of the point and if it belongs to the Mandelbrot set. When drawing the Mandelbrot set in different colors for different periodicities, the result looks as following:

![Image 1: The Mandelbrot set with different colors for different periodicities](https://48c5la-sn3301.files.1drv.com/y4m0bSK91A24fwvrs0BQbvbEcSchE5UVR3mylDDYq0F0vgojVcMStUetrK6KI5KLDzJSZb5n8HvA0fCkUNrgzwaRPg1ranzMhlx4gRlw_B7-97RrlYaYKHjP2cDTBcZhXCBHD9LLD4NFFCutsOVMN7IcPL-qraTLd8Ai9V1r3bk9_j-g0-9G4aklThOs_hUN2YNHMuBhwO9Z20Pd5lmks4UJw/Mandelbrot%2013%20%282%29.PNG?psid=1)
As brighter the color, as higher the periodicity. We can see that the periodicity behaves in certain patterns:
\
1. The larger the 'bud' (the technical term is _cardioid_), the smaller the periodicity. The largest bud in the middle has the periodicity 1, the second largest has the periodicity 2, and so on.
2. All buds touching a larger cardioid increase their periodicity of the size according to the periodicity of the large bud. For example the largest cardioid has the periodicity 1, the next larger has the periodicity 2, the next 3, and so on.\
The cardioids on the largest cardioid increase their periodicity by 1, the cardioids on the cardioid with the periodicity 2 increase their periodicity by 2.

## Periodic behaviour on the real axis
When we start on the point (0|0i) and go towards -∞ on the real axis, like on image 2, we can see that the periodicity is increasing exponentially. Furthermore, the cardioids are shrinking as more we go into the negative area.

![Image 2: The Mandelbrot set with the vector (-1|0)](https://ep4bog-sn3301.files.1drv.com/y4mMGdZzWhj4s-0QrQfha4zpqvo0IXB5UXRpOxSlyMAR1zMqpiqPEwFPuSmoIciNovWuwpJHyc3U-caCqviQgFJ6YXiFiz15BOg5tBSFPLKXezJ2YuU89mbWCa1c6x5gBMgl0-HFjwqYvLYBTzPaFAzfhyYhnhyUPc_ZEDf6fY_ymc1Jj70atLbbdQMJoXnOuhxNzw0Nb0oTURN6sb9sqaB8Q/Mandelbrot%20Y%20Achse.png?psid=1)

    Periodicity of (0|0i) = 1
    Periodicity of (-1|0i) = 2
    Periodicity of (-1.3|0i) = 4
    Periodicity of (-1.4|0i) = 8
    Periodicity of (-1.409|0i) = 16

We can also see in which area which periodicity occurs:

    Periodicity 1: (0,25|0i) to (-0,75249|0i)
    Periodicity 2: (-0,7525|0i) to (-1,253661|0i)
    Periodicity 4: (-1,253662|0i) to (-1,394026|0i)
    Periodicity 8: (-1,394027|0i) to (-1,407416|0i)

We can also calculate the width of each cardioid on the real axis:

    Cardioid with periodicity 1: 1,00249 units
    Cardioid with periodicity 2: 0,501161 units
    Cardioid with periodicity 4: 0,140364 units
    Cardioid with periodicity 8: 0,013389 units

One could further examine the width of the cardioids, as well as the difference in size to other cardioids. But here, I want to concentrate on the periodic behaviour. 
\