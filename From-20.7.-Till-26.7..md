### Monday
* Focusing on color coding.
* Two ways:
  * value.m_glossy = DynamicSpectrum31f::from_array(values);
  * DynamicSpectrum<T, N>::set(foundation::Color<ValueType, 3>&, foundation::LightingConditions&, Intent)
* I was applying that on m_glossy
* Not working!

### Tuesday
* Continuing my work on color coding.
* After a lot of testing it seems that value should be applied to m_beauty which is the final, cumulative value.
* I have color-coded the IPO, IPTO and ITPO cases using: masking > 0 && lambda > 0

Example:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_21_7/microfacet_color_code_v(2%2C0%2C2)_l(0%2C0%2C1).png)
green is IPO, red is IPTO and yellow is ITPO case.

* Started working on color coding in mitsuba
* Future work:
  * finish color coding in mitsuba
  * compare the color coding made in appleseed with theory
  * compare the color coding from mitsuba to appleseed

### Wednesday
* I was using incoming and outgoing directions wrong. So, incoming is light direction and it corresponds to wo in paper (and mitsuba). outgoing is view direction and it corresponds to wi in paper (and mitsuba). Now I have fixed it for sample(), evaluate() and evaluate_pdf(). Also, I have fixed the usage of incoming and outgoing in BRDF evaluation() and sample().
* In not adjoint case (camera to light transport) as we have here, cos(incoming, perturbed) must be added to BRDF value. I was using outgoing instead of incoming. Now I have fixed it in evaluate() and sample().
* Heaviside in masking is missing in mitsuba code. I have sent mail to authors to see why.
  * EST: Sometimes you remove the Heaviside because you want to support something like glass where wi and wo might be in different sides of the surface
* For now it seems that cull check should be used as in microfacet modification as well. But I will have to check that further.
* While testing I have seen that evaluate() is called twice. In both cases outgoing is same and makes sense (view direction). But incoming is different in second call. In first call it makes sense (light direction) but in second case I don't understand what does the direction represents. Scene contains only one point light. This happens in original normal mapping as well.
  * EST: The second evaluate is probably because of MIS.
* Color coding in mitsuba and comparison with appleseed.
* Further work:
  * color code comparison with different angles
  * Heaviside: mail response
  * Cull
  * Suspicious faces in final renders investigation (theory)
  * check the cos(wi,wp) term contribution

### Thursday
* comparison between original normal mapping and microfacet normal mapping both in appleseed and mitsuba:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_23_7/appleseed_modification.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_23_7/mitsuba_modification%C5%BE.png)
Scene contains one point light. That is placed in (x,0,1) where x = {0,1,-1}. Image title shows what is the current x. Also, image title shows if original or microfacet is used. Appleseed scene is bit darker due to roughness value.
There are some things I would like to point out and discuss.
1. Comparing the differences of original and microfacet normal mapping between appleseed and mitsuba it can be seen that behaviour is quite similar. That is, my modification is similar to ground truth.
2. The thing that is "wrong" in both appleseed and mitsuba is that the face opposite to light source is bit brighter in microfacet normal mapping than original normal mapping. And I say "wrong" because it is not due to implementation, rather due to original idea of the microfacet normal mapping. This can be explained using color coding:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_23_7/appleseed_modification_colorcode.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_23_7/mitsuba_modification_colorcode.png)
Just a general notes. Blue in appleseed represents areas where normal map is (quite) similar to original shading normal. In mitsuba they have larger threshold, but it is not changing the final render. So this can be ignored. Only the normal mapped areas are of interest.
Green represents IPO case, red IPTO, and yellow ITPO. And image names contain where the light is (light is placed in (x,0,1) where x = {0,1,-1}).
First, it can be seen that microfacet normal mapping affects the same normal mapped areas both in appleseed and mitsuba.
But more importantly, same normal mapped areas are affected multiple times. For example, middle row (x=1). I would say that this explains why is back facet in this case is brighter. Similar inference can be made for other cases where we have face opposite to light.
Again, that is why I say this is "wrong". Now, this is a part of equation 23. So, I would say this is not due to implementation, rather the theory.

Just for a case of experiment, I took a more complex normal map and did comparison of original normal mapping in mitsuba and appleseed. I have inspected following only visually:

Mitsuba (original and modification)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_23_7/_mitsuba_original_simple6.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_23_7/_mitsuba_microfacet_simple6_uv1-1.png)
Appleseed (original and modification)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_23_7/original_simple6_uv1-1.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_23_7/microfacet_simple6_uv1-1.png)

Currently, it is not important to go into the details. Just a high level observations.
1. comparing behaviour of original normal mapping compared to microfacet normal mapping is similar for mitsuba and appleseed: the image is brighter a bit and we have additional highlights. To connect with previous images: we can see that facets that are darker in original have highlighs in modification. And only those facets that are looking away. As I have mentioned, this can be explained using color coding (that is why I have introduced the simple example first) - multiple scattering happens for the one face due to scattering on tangent facet.
2. Although behavior is similar. It can be seen that the renders in mitsuba and appleseed are mirrored around y axis.
3. Problem in (2) actually pointed to new problem with this normal map (which is OpenGL style, made in Blender). In the case of this normal map I had to scale the V by -1 while creating texture instance in order to get the highlights in place. This had to be done both in appleseed and mitsuba. This is something that I didn't know before, and that is why the examples I showed before had arbitrary highlights.

To point out the important stuff from all I have written by now:
* the only thing that is bit off are those highlights in facets opposite and facing away from the light source. This is present in both my and author code/renders. Color coding explain this so it is not a implementation error rather a specific case of 2nd order scattering presented in the paper. I will investigate this particular problem further but I am currently not sure what to about that.
* for this complex normal map, it seems that V should be scaled by -1, othervise the highlights are off. This is something I should investigate bit more because currently, I don't understand why is this needed at all.

Further work:
* test with normal map "simple2" (light positions, color coding, highlights, UV)
* Theory proof of color coding and explanation of highlights present in modification
* Try different normal maps and see:
  * how mitsuba and appleseed behaves
  * why is scaling -v needed

### Friday
OK, to clear up things with scaling V in UV while creating the texture instance. Appleseed uses DX normal map convention. This is especially important when we have normal maps non-symmetrical around y axis. I had to scale V by -1 in non-symmetrical (y axis) normal map so that I can get DX convention (-y) from OpenGL convention because I am baking maps in OpenGL convention (+y).

OpenGL normal map:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_24_7/simple5_rotbake_GL.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_24_7/rot_gl_y1.png)

DirectX normal map:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_24_7/simple5_rotbake_DX.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_24_7/rot_dx_y1.png)

* Performing tests:
  * different light positions, different normal maps
  * original normal mapping and microfacet comparison in appleseed and mitsuba.
* Quite similar.
* Meeting with Franz and Lars
  * match the parameters in appleseed and mitsuba scenes
    * roughness, light, export (sRGB)
    * try other simpler BRDFs (Lambertian)
  * Redo tests in mitsuba and appleseed (specifically: x=1, y=1, simple6 normal map. Due to H?)
  * change view directions and see if highlights in simple6 are OK
  * complex normal maps (DX!)
    * https://www.pinterest.com/pin/476677941802401478/
    * https://www.pinterest.com/bombjack73/normal-map/
  * open issue for reading normal maps: G channel, 128
  * compare real geometry and its normal maps for highlights

* Performing matching
 * it seems that light intensity in mitsuba should be lower (e.g. 1) while in appleseed higher (e.g. 2)
 * it seems that roughness in mitsuba should be lower (e.g. 0.1) while in appleseed higher (e.g. 0.3)

Comparing Appleseed and mitsuba modification:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_24_7/match_mitsuba/microfacet_x-1y-1.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_24_7/match_appleseed/microfacet_x-1y1.png)

More here: https://github.com/lorentzo/GSOC-Appleseed/tree/master/metalBRDF/results_24_7/match_mitsuba and here https://github.com/lorentzo/GSOC-Appleseed/tree/master/metalBRDF/results_24_7/match_appleseed

### Saturday
* Comparing real geometry highlights and highlights from same normal mapped surface:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_25_7/geom.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_25_7/match.png)