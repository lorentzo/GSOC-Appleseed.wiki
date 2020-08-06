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
  * roughness: mitsuba uses alpha, appleseed uses roughness. Relation alpha = roughness * roughness (if anisotropy = 0). Map roughness to microfacet distribution function's alpha parameter in a perceptually linear fashion (https://github.com/appleseedhq/appleseed/blob/2f760372c5350c6b3a15908caad4ba116ab5c3c5/src/appleseed/renderer/modeling/bsdf/microfacethelper.h#L63)
* very similar appearance in appleseed and mitsuba with the same params.

appleseed:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_29_7/appleseed_%20original_metal_r0.3_pointRGB2_x-1_y1_z1.png)
mitsuba:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_29_7/mitsuba_original_metal_a0.09_pointRGB2_x-1y-1z1.png)

* Dealing with cull. Cull check is present in mitsuba original normal mapping. While it is not present in mitsuba microfacet modification. Existing cull check available in appleseed is not correct for microfacet normal mapping. This is due to IPTO case where incoming is reflected. Therefore, cull check should be performed for IPO, IPTO and ITPO case separately (similar as cosine weight)

appleseed:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_29_7/appleseed_microfacet_metal_r0.3_pointRGB2_x-1_y1_z1_CULLcorrect.png)

mitsuba:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_29_7/mitsuba_microfacet_metal_a0.09_pointRGB2_x-1y-1z1_CULLcorrect.png)

Further work:
* mitsuba for blender
* only environment testing
* se if position is using same units in mitsuba and appleseed.

# Thursday
* testing sample() using only environment light. Simple normal map:

Appleseed original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/appleseed_original_metal_r0.9_envRGB1_simple7.png)

Appleseed microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/appleseed_microfacet_metal_r0.9_envRGB1_simple7.png)

Mitsuba original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/mitsuba_original_simple7_envRGB1_a0.81.png)

Mitsuba microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/mitsuba_microfacet_simple7_envRGB1_a0.81.png)

Color coding: 
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/mitsuba_appleseed_colorcode_simple7.png)

Complex normal map:
Appleseed original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/appleseed_original_metal_r0.9_envRGB1_complex1.png)

Appleseed microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/appleseed_microfacet_metal_r0.9_envRGB1_complex1.png)

Mitsuba original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/mitsuba_oirginal_complex1_envRGB1_a0.81.png)

Mitsuba microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/mitsuba_microfacet_complex1_envRGB1_a0.81.png)

Similar shadows as in mitsuba original are seen for lower roughness in appleseed: 
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_30_7/appleseed_original_metal_r0.6_envRGB1_complex1.png)

# Friday
* Mitsuba for blender:
  * http://mitsuba-renderer.org/plugins.html
  * Download mitsuba-blender plugin. Add plugin to scripts/addons. Add path to mitsuba instalation.
  * Exporting works good for camera, geometry and light position.
* Using simple material for scene environment matching: diffuse:
  * same in appleseed and mitsuba with same parameters
  * appleseed diffuse with normal mapping is not working?
* Scene matching with metal and environment:
  * beside roughness, normal incidence should be used.
    * mitsuba uses either explicit material or eta and k of index of refraction. Using: Al
    * appleseed uses normal incidence. Using 0.93 which is Al.
* comparing metal (Al, 0.93), env light, roughness (0.9/0.81alpha, 0.5/0.25alpha)
  * appleseed original is much brighter in areas where mitsuba is dark
  * microfacet in appleseed and mitsuba behave the same
* area light tests with metal material:
Mitsuba original and microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/mitsuba_original_simple6_area.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/mitsuba_microfacet_simple6_area.png)
Appleseed original and microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/appleseed_original_simple6_area.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/appleseed_microfacet_simple6_area.png)
Mitsuba microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/mitsuba_microfacet_circle_area_metal_r0.09.png)
Appleseed microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/appleseed_microfacet_circle_area_metal_r0.3.png)
Problem with brightness jump. All other is OK.

Area light testing with new normal map:
Mitsuba original and microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/mitsuba_original_circle2_area_metal_r0.09.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/mitsuba_microfacet_circle2_area_metal_r0.09.png)
Appleseed original and microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/appleseed_original_circle2_area_metal_r0.3.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_31_7/appleseed_microfacet_circle2_area_metal_r0.3.png)

General behavior is OK.