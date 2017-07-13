In the introduction we saw that the values in the list of the iterated points can jump between certain points. On this behaviour we can determine the periodicity of the point and if it belongs to the Mandelbrot set. When drawing the Mandelbrot set in different colors for different periodicities, the result looks as following:

![The Mandelbrot set with different colors for different periodicities](https://48c5la-sn3301.files.1drv.com/y4m0bSK91A24fwvrs0BQbvbEcSchE5UVR3mylDDYq0F0vgojVcMStUetrK6KI5KLDzJSZb5n8HvA0fCkUNrgzwaRPg1ranzMhlx4gRlw_B7-97RrlYaYKHjP2cDTBcZhXCBHD9LLD4NFFCutsOVMN7IcPL-qraTLd8Ai9V1r3bk9_j-g0-9G4aklThOs_hUN2YNHMuBhwO9Z20Pd5lmks4UJw/Mandelbrot%2013%20%282%29.PNG?psid=1)

As brighter the color, as higher the periodicity. We can see that the periodicity behaves in certain patterns:

1. The larger the 'bud' (the technical term is _cardioid_), the smaller the periodicity. The largest bud in the middle has the periodicity 1, the second largest has the periodicity 2, and so on.
2. All buds touching a larger cardioid increase their periodicity of the size according to the periodicity of the large bud. For example the largest cardioid has the periodicity 1, the next larger has the periodicity 2, the next 3, and so on.\
The cardioids on the largest cardioid increase their periodicity by 1, the cardioids on the cardioid with the periodicity 2 increase their periodicity by 2.

## Periodic behaviour on the real axis
When we start on the point (0|0i) and go towards -∞ on the real axis, like the next image, we can see that the periodicity is increasing exponentially. Furthermore, the cardioids are shrinking as we go further into the negative area.

![The Mandelbrot set with the vector (-1|0)](https://ep4bog-sn3301.files.1drv.com/y4mMGdZzWhj4s-0QrQfha4zpqvo0IXB5UXRpOxSlyMAR1zMqpiqPEwFPuSmoIciNovWuwpJHyc3U-caCqviQgFJ6YXiFiz15BOg5tBSFPLKXezJ2YuU89mbWCa1c6x5gBMgl0-HFjwqYvLYBTzPaFAzfhyYhnhyUPc_ZEDf6fY_ymc1Jj70atLbbdQMJoXnOuhxNzw0Nb0oTURN6sb9sqaB8Q/Mandelbrot%20Y%20Achse.png?psid=1)

    Periodicity of (0|0i) = 1
    Periodicity of (-1|0i) = 2
    Periodicity of (-1.3|0i) = 4
    Periodicity of (-1.4|0i) = 8
    Periodicity of (-1.409|0i) = 16

We can also see in which area which periodicity occurs:

    Periodicity 1: (0.25|0i) to (-0.75249|0i)
    Periodicity 2: (-0.7525|0i) to (-1.253661|0i)
    Periodicity 4: (-1.253662|0i) to (-1.394026|0i)
    Periodicity 8: (-1.394027|0i) to (-1.407416|0i)

We can also calculate the width of each cardioid on the real axis:

    Cardioid with periodicity 1: 1.00249 units
    Cardioid with periodicity 2: 0.501161 units
    Cardioid with periodicity 4: 0.140364 units
    Cardioid with periodicity 8: 0.013389 units

One could further examine the width of the cardioids, as well as the difference in size to other cardioids. But here, I want to focus on the periodic behaviour.\
\
From the point (0|0i) to the point (-1.4074|0i) the periodicity increases exponentially. This changes from the point (-1.4078|0i):

    Point (-1.40775|0i): Periodicity 8
    Point (-1.4078|0i): Periodicity 40
    Point (-1.40785|0i): Periodicity 8
    Point (-1.4079|0i): Periodicity 8
    Point (-1.40795|0i): Periodicity 16
    Point (-1.408|0i): Periodicity 8
    Point (-1.4081|0i): Periodicity 16
    Point (-1.40815|0i): Periodicity 56
    ...

The periodicity jumps between very high and low values. This behaviour continues to the point (-1.4167|0i). Between (-1.41675|0i) and (-1.4189|0i) the periodicity is then 12. After that, the periodicity continues leaping. The values are referenced in the next image.

![Periodic behaviour between the points (-1.4|0i) and (-1.45|0i)](https://pzmspg-sn3301.files.1drv.com/y4mBe3Hr3hjHTt1wdjem-ogEQWv_DIWjdKzop4N22GkBE5zi9iR_xBM37qpRnkXrNDcwM_WtN_GJYJpBqYSRHl0kVCPbPBb1sM4o286YgUjZTjkx6k9kacdU56d5qrBZ4WrHzSln64I6lNXhr-k1dY4Ih6MkaKe1xF73AMoFyaIa9NecEnlf9O-lq1nVt-qX3z_uKIh_Y2r_nVuYXlk1nhWxA/Periodisches%20Verhalten%201.png?psid=1)

The points with the periodicity 0 in the diagram behave chaotic. The next image shows a detail of the image above.

![Periodic behaviour between the points (-1.407|0i) and (-1.41|0i)](https://pdzeow-sn3301.files.1drv.com/y4mi0wFNbrUEQcEf2jS1u-Du8PeICq0X_-XhvVzGFFSgIQ3ReiGC_ZamqH8gPjDCVWYL4j3-nWKdlYGSjHBOcF6O0XUG1jZqkmFCAZPmBHAFAiPYzNgkuF3Yg_l50jnoT1T76M0WDMOM_82lmLV1j1O5yLVuIos06aYqN4scP3hkTCvkatNq6SAIY2r1QqWiN91TlRIRsluIQnSYomGGQWUcA/Periodisches%20Verhalten%202.png?psid=1)

Between the points (-1.45|0i) and (-2|0i) the periodic behaviour is very chaotic. The most points in this section have the periodicity 0 in the diagram, which means that the periodic behaviour is chaotic or too high.

![Periodic behaviour between the points (-1.45|0i) and (-2|0i)](https://cckcma-sn3301.files.1drv.com/y4mU9gGstk41GJMGP_3oMVsMzAfUirbYxF2FIjR4pFR89Mcm2wsTnWuqSSlvtXRxATJGIlmtq0p8RzMc3qSpL0k4yulo7msASJMKP8-q8CAWOAMBz2wmMA3H7xINuNzyO3RXRefEdNgJARFUsyr1TVN11S4Bz1kaC_PCs3gEE7417c3Jziqea2ZeJmGKTUChLL8X6wppzZq_guK9AhxPeAvxg/Periodisches%20Verhalten%203.png?psid=1)

## Periodic behaviour between cardioids
The borders between the cardioids are very different. Some borders are very clear, for example the end of the Mandelbrot set in the positive area on the real axis.

![Periodic behaviour between (0|0i) and (1|0i)](https://zjefjg-sn3301.files.1drv.com/y4ms8ZTUVF4VR4ymUbkAC6gPguosfNT6HkGplWqUxlTF7qP0vrCNyM3DDbP5nT2Hn_TOaKk99K1vF0_5_vhaJzOhj5pHQEq6ZPflpzMYlGdnqUHgv2qosEqmwAPvIJC0418nK5Q4ixRzWESGukvkZCFdEyTlR5i734ORHGou1MhUOKOqlClN6qbi5PoW0crR08dLKWSC7Q6nEL1qYE5cn9rNQ/Periodisches%20Verhalten%204.png?psid=1)

Exactly from the point (0.25|0i) towards positive infinity the points diverge and don't belong to the Mandelbrot set. In the above image divergent points are marked with periodicity -1.\
The border between the cardioid with periodicity 1 and periodicity 2 is also very clear. The border is exactly between the points (-0.752|0i) und (-0.753|0i). The same is the case with the borders between the cardioids with the periodicity 2, 4 as well as between the cardioids with the periodicity 4 and 8.\
The border between the cardioids with the periodicity 2 and 4 is between (-1.253661|0i) and (-1.253662|0i).
Between the cardioids with the periodicity 4 and 8 the border is between (-1.394026|0i) and (-1.394027|0i).

![Periodic behaviour between (-1.394026|0i) and (-1.394027|0i).](https://mr1egw-sn3301.files.1drv.com/y4mOZqbJVJhajIArs6yH2J8zIELjChUznhNg5lSPz1Qi_1y5lcmPdJckd5B-luXe8aKAs2gZmNGtRnMn3Er2SbottVrPMzTFH1H2IUufARS6-24A1tk7rd659OE8k6sh2yoZOs8iwsitfC7S2IZdjfc3WfM8u-4IGWT7L-PfMwcnxXFukxUOYwdt9EcjB2FkU1hhKuG8a7xDdeBpFDBXR2V2A/Periodisches%20Verhalten%205.png?psid=1)

As we saw before, from the point (-1.40775|0i) on there is no real border. In this section, the values of the periodicity fluctuate very strong.\
The next borders is on the point (-2|0i). This is the end of the Mandelbrot set. The border is very clear like on the point (0,25|0i) on the other side of the set. Before the border, the periodicity behaves chaotic, but exactly on the point (-2|0i) the periodicity is 1.

![Periodic behaviour between (-1.999|0i) and (-2.001|0i)](https://antuaw-sn3301.files.1drv.com/y4mdhg9yW64gzqXTstTh7MZYYo8No4O0NxLIkUwq6azdnZFUH_7uo1CpcE6zmxYjs4U2kfp0xsRHK477L_2q_2noQraDWOH2gHJ-iZSutCutBWsUkpqvwyiVaImyJyCzrGNy5VAvi7I9bjb0WJnnHAMsGmEHjazkYW0jniJNJvO2fDS7pAiNNgXM66Yx5FJc2PNo2wq0w1wIV-1YdJmnCbT2g/Periodisches%20Verhalten%206.png?psid=1)