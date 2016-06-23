Welcome to the quickhull wiki!

I am using this library and I think I found a problem. Not sure where to post this question so I am posting it here.

If I have a set of four points:

`(-3.000000 -0.250000 -0.800000)
(-3.000000 0.250000 -0.800000)
(-3.125000 0.250000 -0.750000)
(-3.125000 -0.250000 -0.750000)`

I am able to create a hull but the hull only has two triangles:

`-3.000000 -0.250000 -0.800000   -3.437502 0.250000 -0.624999   -3.000000 0.250000 -0.800000
-3.437502 0.250000 -0.624999   -3.000000 -0.250000 -0.800000   -3.437502 -0.250000 -0.624999'

I would have thought there would be four triangles since the 4 input points above form a tetrahedron. Am I missing something?

Thanks,
shekarm.shekarm@gmail.com
`