### Monday
* I have compiled the mitsuba and integrated the code given by the authors. Also, I spent some time to figure out how to create the scenes in mitsuba.
* I have spent some time learning how to create normal maps from geometry in blender. Now I can have same bumps in both geometry and normal map version.
* I have created a simple scene both in appleseed and mitsuba. The scene contains one plane with one bump. One point light on the right. Scenes are quite similar, but some camera properties should be further configured for mitsuba scene. Also, it seems that same roughness values can not be used. I will investigate this further. 
* Now the evaluate() can be tested because outgoing direction is camera and incoming is point light.

Mitsuba original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_13_7/mitsuba_original.png)

Mitsuba microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_13_7/mitsuba_microfacet.png)

Appleseed original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_13_7/137simple_original_lightright.png)

Appleseed microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_13_7/137simple_modification_lightright.png)

### Tuesday
* Learned more about scene creation in mitsuba.
* Created geometry in Blender, baked it into normal map
* Created same scene in appleseed and mitsuba. 