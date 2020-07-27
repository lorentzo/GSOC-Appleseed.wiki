### Monday
* Verify the highlights by comparing normal map and geometry and changing the view vector.
Geometry:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/geom6_y-1.png)
Normal map:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/original_y-1.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/wiggle.gif)
* Matching the appleseed and mitsuba. To get the same visual appearance:
  * light intensity must be higher in appleseed
  * roughness should be higher in appleseed
Simple, appleseed:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/metal_match.png)
Simple, mitsuba:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/metal_match.png)
* Comparing appleseed and mitsuba modification with the matched appearance

Mistuba original: 
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/original_complex_mitsuba.png)
Mitsuba modification: 
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/microfacet_complex_mitsuba.png)
Appleseed original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/original_complex_appleseed.png)
Appleseed modification:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_27_7/microfacet_complex1_appleseed.png)
In some cases additional shadows exist in appleseed modification. Those shadows are correct because they are not visibile to light as it is visible in original render.
Those shadows are existing in appleseed microfacet modification because of cull check.
* making mitsuba renders sharp.
  * problem was in film filtering.

* Further:
  * mirroring in mitsuba
  * matching mitsuba and appleseed with same parameters
  * testing with environment (sample)
  * create a switch for microfacet modification