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

### Tuesday
* Implementing switch/flag to enable/disable microfacet normal mapping.
  * Implemented in BSDF as optional`InputValues` (`metadata`) which can be set in project file or OSL closure. 
  * Example for `metalBRDF`. 
    *`metalBRDF` is inheriting the `BSDF` which is inheriting `Entity`. `Entity` has `get_params()` function which gives `ParamArray` which has `get_required()` or `get_optional()`. 
    * microfacet_normal_mapping flag is first defined in `metalBRDF.h` in `InputValues`, then in `metalBRDF.cpp` set to `m_inputs` and add to `metadata`.
* Making tests with sheenBRDF (good for cloth). 
  * sheen is quite dark, therefore light should be closer.

Original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_28_7/original_sheen_z0.1x0.2.png)

Microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_28_7/microfacet_sheen_z0.1x0.2.png)

* Testing the modification under environment light in mitsuba and appleseed
  * hard to make same visual appearance with same parameters.

appleseed original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_28_7/original_complex1_appleseed.png)

appleseed microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_28_7/microfacet_complex1_appleseed.png)

mitsuba original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_28_7/original_complex_mitsuba.png)

mitsuba microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_28_7/microfacet_complex_mitsuba.png)

* Further:
  * testing the modification under environment lighting 
    * mitsuba scene, appleseed scene.
    * simpler scenes.
    * finding suspicious highlights/shadows and color-coding.

### Wednesday
* problem of mirroring normal map in mitsuba compared to appleseed (e.g. simple6):
  * "Sensors in Mitsuba areright-handed" -- mitsuba manual pg 135 -- "To switch the handedness, flip any one of the axes, e.g. bypassing a scale transformation like <scale x="-1"/> to the sensor’s toWorld parameter."
  * Problem appeared because appleseed scene was exported from blender, and mitsuba camera was set using look-at notation. 
* problem of matching appleseed and mitsuba scenes:
  * color spaces: srgb, linear_rgb, spectrum. While defining point, const_environment or diffuse reflectance/illumination use same colorspace.
  * roughness: mitsuba uses alpha, appleseed uses roughness. Relation alpha = roughness * roughness (if anisotropy = 0). Map roughness to microfacet distribution function's alpha parameter in a perceptually linear fashion.