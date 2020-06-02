### Monday
* Fixing space where vector calculation is done.
  * Calculating G and lambda: all vectors should be in local space. If vector is in world space then transform it using basis created around original shading normal.
  * All vectors passed to nested BRDFs should be in world space.
  * All vectors returned from BRDFs are in world space.
* Fixing Vector3d to Vector3f casting. Franz, even better:
  * `const Vector3d v1(1.0, 2.0, 3.0);`
  * `const Vector3f v2(v1);`
  * `const Vector3f v3 = 2.0f * Vector3f(v1);`
* Running some test scenes. 
  * Results below. New artifact: probably view direction is used wrongly. Note how the result is different for plane (1st image) and sphere (2nd image)
  * Still nan sample values are present.
  * Est mentioned furnance test. But for metalBRDF it is not possible. Maybe glossyBRDF?
    * there is a param to disable fresnel in glossy and with that you can run a furnace test by setting reflectance to 1 and using a constant environment, energy compensation test scenes
* Further work:
  * Use simpler casting method.
  * Figure out what is wrong with view vector or global-local transformations which are causing the artifacts below.
  * Figure out nan values.
  * make project plan more specific.

Default: 
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_1_6_2020/metalBRDF7063.png)

Microfacet Based:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_1_6_2020/7063.png)

Default
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_1_6_2020/papermetalBRDF.png)

Microfacet based:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_1_6_2020/paper.png)

Other results: https://github.com/lorentzo/GSOC-Appleseed/tree/master/metalBRDF/results_1_6_2020

### Tuesday
* Fixing the artifacts from yesterday.
  * The problem was that clamped dot product should be used in lambda and shadow calculation.
* New results.

Default:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_2_6_2020/sin_default.png)

Microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_2_6_2020/sin_microfacet.png)

Default:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_2_6_2020/8900_default.png)

Microfacet: 
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_2_6_2020/8900__microfacet.png)

Seems like details are darker and more visible. In those cases not all microfacet correction factors are used.

Default:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_2_6_2020/paper_default.png)

Microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_2_6_2020/paper_microfacet.png)

Now, the view, light and object is changed. We have errors again! Lambda values are often NaN! Figure out the problem.

Other results: https://github.com/lorentzo/GSOC-Appleseed/tree/master/metalBRDF/results_2_6_2020

Further work:
* Create some scene in Blender and try different textures.
* Figure out why is lambda NaN for different orientations.

