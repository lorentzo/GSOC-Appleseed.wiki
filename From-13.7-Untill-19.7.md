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

We have three cases that depend where the light is.
1) light position (1,0,1). In this case light is at "bottom". This case is same for microfacet and regural normal mapping. And it is correct for both if we look at scene with only geometry.
2) light position (0,0,1). In this case light is at the "middle". In regular normal mapping far (in this case perturbed) facet is not visible (black). Which is true if we look at the geometry scene. But in case of microfacet modification that facet is visible. The reason for that is i->t->p->o case. Incoming direction (view), which is obstructed in regular normal mapping, is reflected on tangent facet and now visible to far facet (which is actually the perturbed facet). I did a single pixel render in mitsuba to confirm this. For a pixel on far facet: incoming (view) vector (0.74, 0.005, 0.68) is reflected on tangent facet (0.999, -0.006, 0) and results in (-0.74, 0.01, 0.68). Outgoing (light) direction is (0.18, 0.014, 0.98). Far (perturbed in this case) facet has direction (-0.71, 0.003, 0.71). Therefore, evaluating BRDF with outgoing and reflected incoming (i->t->p->o case) results in gray (visible). 
3) light position (-1,0,1). Light is at "top".
3.1) Closer (in this case perturbed) facet is visible. This is due to i->p->t->o case. Outgoing direction which is obstructed in regular normal mapping is reflected on tangent facet and therefore visible to perturbed facet. Again, single pixel rendering confirms this. Outgoing (light) (-0.8, -0.03, 0.6) is reflected at tangent facet (-0.9999, -0.0055, 0) and results in (0.03, 0.13, 0.99). Incoming (view) is (0.64, -0.01, 0.76). Perturbed facet (0.71, -0.031, 0.71). Therefore, this facet is visible. This is not true as we can see in geometry scene.
3.2) Far (in this case perturbed) facet is visible. In this case i->t->p->o case is responsible for that. Incoming which is obstructed in regular normal mapping is reflected at tangent facet and therefore visible to perturbed (far) facet. Using single pixel test incoming direction (0.75 -0.0002 0.66) is reflected at tangent facet (-0.9999, -0.0055, 0) and results in (-0.75 0.0081 0.66). Outgoing direction is (0.27 -0.0006 0.96). Perturbed facet is (-0.71 0.004 0.71).

I have also made sketches for these cases: https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_16_7/mitsuba.pdf
To conclude, the reason why the regular normal mapping differs from microfacet modification is due to 2nd order scattering (i->p->t->o and i ->t->p->o) cases. That is, reflection on tangent facet

Therefore, I have created the lower geometry:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_16_7/geometry.gif)

normal mapping regular

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_16_7/regular_normal.gif)

normal mapping microfacet

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_16_7/microfacet.gif)

### Friday
* Comparing single pixel renderers in appleseed and mitsuba.
  * view (wi mitsuba, outgoing appleseed) is same. The y coordinate is bit off. Difference might be due to transformation of camera. 
  * light (wo mitsuba, incoming appleseed) is same. But for some reason the y coordinate is bit off. But difference is small and it is the same for other light positions. 
  * perturbed normal is same, but y coordinate is different in some cases. The case is when G channel is 128 and y should be 0 but in appleseed is -0.0039 and in mitsuba is 0.0039.
  * intersection probability is same. Check!
  * masking function is different. Why?
* Lars made some really nice real life experiments
  * "Question is: Are the black areas in the (regular) normal mapped result shadow/non-reflection black, or are they black as in the 1st Figure of the paper?
If they're black because they should be, then the microfacet modification can create non-plausible results, which we should at least know. If they're black because there is some problem as described in Figure 1, then the microfacet code would improve correctness."
* Meeting with Lars:
  1. Fix normal map problem with y coordinate.
  2. Take a little time to compare masking and intersection probs bit further
  3. Make color coding. "And I thought about not just coloring the two cases they had there [in the paper]. As soon as you know how to color the scene by things that happen during the rendering process, you can color everything that's interesting (e.g. you could colorcode in RGB which path contributes how much to the result, e.g. by having i -> p -> o = Red, i -> t -> p -> o = Green and i -> p -> t -> o = Blue or so)
Or other things that are important to debug then.
That way, you don't just have to rely on a single-pixel debug mechanism, but can have a broader overview of what happens"
  4. Return to microfacet in general with color-coding knowledge. 

* Comparison of masking function: Heaviside function is zero in my code and it doesn't exist in mitsuba modification. 
  * outgoing is called twice. Only incoming (light) vector is different. Currently it doesn't make sense.