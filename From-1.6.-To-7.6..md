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

### Wednesday
* Creating new scenes in Blender:

Existing metalBRDF:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_3_6_2020/default.png)

NaN values are present. Franz on debugging NaN values:
> basically the process for efficiently investigating this kind of problem is the following:
> 1. configure the project to use 1 spp in final mode, and to use a single thread
> 2. configure the frame to use box filtering with 0.5 radius
> 3. do a first render in debug and note the coordinates of the first pixel reported as invalid
> 4. configure the frame to set a window on that single pixel
> 5. render again and make sure the (single) pixel is still reported as invalid
> 6. render again, this time with breakpoints in the metal BRDF methods

Microfacet based modification:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_3_6_2020/microfacet.png)

Existing:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_3_6_2020/default2.png)

Microfacet modification (original shading normal used for basis):

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_3_6_2020/microfacet2_original_shading_normal.png)

Microfacet modification (geometric normal):

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_3_6_2020/microfacet2_geometric_normal.png)

Franz:
> so to summarize:
> - appleseed's geometric normal is normalize(cross(edge1, edge2)), i.e. it's the true normal vector (local_geometry.shadingpoint.get_geometric_normal)
> - appleseed's unperturbed shading normal is the result of interpolating vertex normals of the triangle; "unperturbed" means "not affected by bump mapping or normal mapping"; for maximum confusion, the paper calls this normal the geometric normal (local_geometry.shadingpoint.get_original_shading_normal)
> - appleseed's (possibly perturbed) shading normal is the shading normal after optionally applying bump or normal mapping (local_geometry.shadingpoint.get_shading_normal)

Further investigation showed that most of the contribution is by value calculated in evaluate(). More correct: by masking factor.

Franz:

> sample() is used when we need the BSDF to tell us where to scatter next, for instance (i.e. during path tracing) while evaluate() is used to evaluate the BRDF when the pair of incoming and outgoing directions is known

Further work:
* Investigate masking function in evaluate()
* Why are correction factors different for evaluate() and sample()?

### Thursday
* Intersection probability should be understood as switch between light incoming on perturbed or tangent facet. Once that is decided, masking function is applied. 
* The most contribution is from masking function which is in interval [0,1]. It only lowers the BRDF value. And it causes the occurrence of even more black regions.
  * Theory: https://github.com/lorentzo/GSOC-Appleseed/tree/master/theory/2nd_order_scattering
* The only way to remove the black regions on original implementation is to have multiple scattering on that places (because more BRDF values are obtained).
  * It seems that Masking function is "activated" in wrong places. Masking function should decrease value while multiple scattering, not always.
* Franz on sample() and evaluate():
> sample() determines the incoming direction (that's its primary job), you can't pass it an existing incoming direction, but indeed, given an outgoing direction + an incoming direction returned by sample(), if you pass this pair of directions to evaluate(), then it will return the same BSDF value as sample()
> BSDF always calculate the incoming direction for a given outgoing direction

> the conventions are laid out in renderer/modeling/bsdf/bsdf.h:
> //
> // Bidirectional Scattering Distribution Function (BSDF).
> //
> // Conventions (Veach, 3.7.5, figure 3.3 on page 93):
> //
> //   * All direction vectors are expressed in world space.
> //
> //   * All direction vectors are unit-length and pointing outward.
> //
> //   * All probability densities are measured with respect to solid angle.
> //
> //   * When the adjoint flag is false, such as in path tracing, the BSDF
> //     characterizes the light flow.
> //
> //   * When the adjoint flag is true, such as in photon tracing, the BSDF
> //     characterizes the importance flow.
> //
> //   * Regardless of the adjoint flag, light and importance always flow
> //     from the incoming direction to the outgoing direction.
> //
> //   * The incoming direction is always the sampled direction.
> //

> sample:
>   given outgoing, determine incoming via sampling, then return BSDF value for (incoming, outgoing)

> evaluate:
>   given incoming and outgoing, return BSDF value for (incoming, outgoing)
> in a way we could simplify sample() such that it only determines incoming, and the user would then call evaluate() to determine the BSDF value
> but sample() usually already does a lot of the work so it's more efficient to also have it return the BSDF value

* Future work:
* Figure out why is masking function causing problems.

### Friday
* What if perturbed normal shouldn't be tranformed to local space, but all other vectors should be transformed in perturbed normal space? 
* Meeting with Lars.
  * Getting that metalBRDF (microfacet based) going
  * Getting the metalBRDF PR ready
  * Investigate NaNs
