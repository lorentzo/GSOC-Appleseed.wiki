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

Geometry:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_14_7/geom.png)

Normal map:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_14_7/normal_map.png)

Mitsuba original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_14_7/mitsuba_original1.png)

Mitsuba microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_14_7/mitsuba_modification1.png)

Appleseed original:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_14_7/appleseed_original1.png)

Appleseed microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_14_7/appleseed_modification1.png)

Est:
* Check that normal maps are interpreted in the same coordinate system and also check the Y up vs Z up difference between appleseed and mistuba

Lars:
* I'd focus on figuring out what's wrong with the normal map

Franz:
* put aside the microfacet modification stuff entirely
* keep in mind that there are two normal map conventions (DirectX and OpenGL). Make sure to fully understand how normal maps work, how they're interpreted in both conventions, etc. and make sure you're able to use the normal map correctly in both Mitsuba and appleseed before even considering the microfacet stuff

### Wednesday
DirectX VS OpenGL convention:
* http://www.werwackfx.com/index.php/graphictools/graphicsarticles/graphics-articles/45-normalmapsart
* https://doc.babylonjs.com/how_to/normal_maps
* https://blender.stackexchange.com/questions/100017/directx-vs-opengl-normal-maps
* https://community.foundry.com/discuss/topic/129960/directx-normal-or-opengl-normal
* Difference in what direction the graphics API thinks the V direction of UV goes (starting at bottom left and going up, or starting at top left and going down).
 * OpenGL expects the first pixel in the texture to be at the bottom (lower-left pixel) and can be thought of as bottom up
 * DirectX expects the first pixel in the texture to be at the top (upper-left pixel) and can be thought of as top down
* Difference between the two formats at the file level is that the Y coordinate is inverted, positive being up in OpenGL and down in DirectX. If you assume the R, G, and B channels map to the coordinate system X, Y, and Z, you can see that we only need to change the G channel of the texture to convert between the formats.
  * Note that the orientation of the V axis, in the texture coordinates system, is not reliable to define the type of normal map used by an application.
* Checking the normal map:
  * understand if details on the texture are embossed (stands proud of the surface) or debossed (does not stand proud of the surface)
  * "In DirectX style the pink is at the top right side of an extruded shape"

The problem was in rotation of normal map. Blender by default bakes normal map for OpenGL convention and mitsuba uses openGL convention. I have rotated the map therefore the problem appeared.

Correct original normal mapping (plane is rotated):
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_15_7/original_correct_rotated.gif)

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_15_7/original_correct.gif)

It might seem wrong, but looking at geometry:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_15_7/geometry.gif)

Now, microfacet modification:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_15_7/microfacet_correct.gif)

It seems more is visible then it should be.

### Thursday
Analysis of mitsuba implementation of microfacet modification:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_15_7/microfacet_correct.gif)

* In the case when the light is (1,0,1) the modification is correct (see real geometry)
* In the case when light is (0,0,1), the opposite (far) plane is visible due to i->t->p->o case. Incoming (view) vector (0.74, 0.005, 0.68) is reflected on tangent facet (0.999, -0.006, 0) and results in (-0.74, 0.01, 0.68). Opposite (perturbed in this case) facet is (-0.71, 0.003, 0.71) and outgoing (light) is (0.18, 0.014, 0.98). Therefore, opposite (far/perturbed) plane is "visible" and not black. This is not correct (see real geometry)
* In the case when light is (-1,0,1) both closer and far facet are visible.
  * closer facet. IPO and IPTO cases are activated. I think that IPTO case cause problems. Similar as above, outgoing (light) (-0.8, -0.03, 0.6) is reflected at tangent facet (-0.9999, -0.0055, 0) and results in (0.03, 0.13, 0.99). Incoming (view) is (0.64, -0.01, 0.76). Perturbed facet (0.71, -0.031, 0.71). Therefore, this facet is visible, but it shouldn't be.
  * far facet. ITPO case is activated. Similarly as above, incoming is reflected and then incoming, outgoing and perturbed facet look in the same direction. Therefore, it is visible but it shouldn't be.

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_16_7/mitsuba.pdf)