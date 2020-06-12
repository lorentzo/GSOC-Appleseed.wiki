### Monday
* Most of the artefacts are now removed.
  * The problem was how was the cos(theta) and sin(theta) calculated, where theta is angle between vector and basis normal.
  * I have used manually calculated cos(theta) and sin(theta) using vector in question and basis normal.

My modification:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_8_6_2020/8_6.png)

Existing: 
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_8_6_2020/default2.png)

* Further work:
  * figure out why existing normal mapping black areas exist.

### Tuesday
* Using simpler test scene for testing.
* It seems the most error is produced in `evaluate()` for i->p->o path.
* It seems that `sample()` is used only for calculating the incoming direction.
* Partially, `pdf()` is causing errors too.

Eixisting normal map:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/968_default.png)

Modification:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/968.png)

Existing normal map (light to the right):

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/9611-Ldef.png)

Modification:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/969-L.png)

Light position is not changing the artefacts.

Different camera positions do not change the artefacts.

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/9630.png)

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/9631.png)

### Wednesday
* I have figured out why artefact occurred:
   * I have transformed incoming, outgoing and shading normal in basis constructed around world normal. And then when I was calculating dot product for sin(theta), cos(theta) and others, I have used world basis normal.
  * Idea is to use all vectors in world space but then dot product should be manually calculated OR
  * transform vectors to local space and then calculate sin(theta) and cos(theta) using local normal which is (0,1,0) in appleseed.
  * I am using the first way. All vectors are in world space.
* Also, I have figured out that function for calculating tangent vector gave wrong values.
* Current results are quite similar to the existing normal map. That is, the same black regions exist.
  * I have explored this problem. It turned out that for pixels in those black regions the `evaluate()` is not called at all! Only `sample()` is called. But `sample()` is calculating the incident direction while `evaluate()` is calculating value. Therefore, microfacet based normal mapping can not be applied on value because `evaluate()` is not called.

Existing metalBRDF:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_10_6/106CRdef.png)

Modification:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_10_6/106CR.png)

* Further work:
  * Examine what happens at pixel level and figure out if my modification contains some error. If `sample()` is called, maybe I can make somehow that incoming direction is calculated correctly and then `evaluate()` would be called.
  * Examine what happenes at pixel level and figure out why is `evaluate()` not called.

### Thursday
* I have figured out that during tangent calculation vector is not normalized. Now I have much brighter image with brighter highlights. 
* For pixels in black regions `evaluate()` is not called, only `sample()`:
  * Assumptions: `evaluate()` not called is because the incoming direction calculated by `sample()` is invalid (i.e. under the surface).
  * Fix #1: try to figure out if `sample()` modification can fix the incoming vector calucation.
  * Fix #2: try to locate where exactly the `evaluate()` is discarded.
  * Interesting blender thread: https://developer.blender.org/T51008

Modification:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_11_6/106CTdef.png)

Classic:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_11_6/106CTdef.png)

### Friday
* I have traced the rendering process all the way from intersect to `metalBRDF::evaluate()` for one pixel in order to find out why is not called.
  * The rendering process is exaplained here: https://github.com/lorentzo/GSOC-Appleseed/wiki/Rendering-process
  * It turned out that the rendering process for good and bad pixels is same all the way! Except that in materialsampler.cpp, the m_bsdf->evaluate() is not called for some reason. 
* Meeting with mentor.
  * I have opened wiki page for Issues: https://github.com/lorentzo/GSOC-Appleseed/wiki/Issues

Good pixels:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/rendering_process/good_pixel.png)

Bad pixels:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/rendering_process/bad_pixel.png)