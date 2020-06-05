Code is available [here](https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/) -- author implemetation in mitsuba.

Mitsuba documentation [here](https://www.mitsuba-renderer.org/api/group__librender.html).

`NormalMapMicrofacetDefault` represents analytical model where 2nd order scattering is supported and where tangent facet has specular BRDF.

`NormalMapMicrofacetDefault` constructor requires:
* BRDF -- BRDF of the perturbed facet
* Texture -- normal map

`NormalMapMicrofacetDefault` (supplemental code) inherits BSDF in [BSDF.h](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/include/mitsuba/render/bsdf.h) and behaves like any other BRDF by implementing:
* `sample(BSDFSamplingRecord, )` -- Sample the BSDF and return the importance weight (the value of the BSDF divided by the probability density of the sample, multiplied by the cosine foreshortening factor when a non-delta component is sampled). When the probability density is not explicitly required, this function should be preferred
* `sample(BSDFSamplingRecord, )` -- similar as above but used when probability density is explicitly required
* `eval(BSDFSamplingRecord, )` -- Evaluate the BSDF f(wi, wo) or its adjoint version f^{*}(wi, wo). Query the BSDF as a whole or pick out individual components. When querying a smooth (i.e. non-degenerate) component, it already multiplies the result by the cosine foreshortening factor with respect to the outgoing direction.
* ``pdf(BSDFSamplingRecord, )`` -- Compute the probability of sampling bRec.wo (outgoing) (given bRec.wi (incoming)). Probability density that would result when supplying the same BSDF query record to the sample() method. 

### General Parameters
`BSDFSamplingRecord` defined in BSDF.h. 
 *  constructed with:
    * surface interaction (Intersection) and sampler (Sampler)
    * surface interaction (Intersection) and an outgoint direction (wo)
    * surface interaction (Intersection) an an incident/exitant direction (wi, wo) 
 * It contains the following data which is used for BSDF sampling and evaluation:
    * `its` (Intersection) -- underlying surface interaction  Defined in [shape.h](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/include/mitsuba/render/shape.h). Container for all information related to a surface intersection:
      * `toWorld()` -- Convert a local shading-space vector into world space (using `shFrame.toWorld()`)
      * `toLocal()` -- Convert a world-space vector into local shading coordinates (using `shFrame.toLocal()`)
      * `getBSDF()` -- Returns the BSDF of the intersected shape.
      * `getNormalDerivative()`
      * `shape` (Shape) -- associated shape
      * `p` (Point) -- Intersection point in 3D coordinates
      * `geoFrame` (Frame) -- Geometry frame
      * `shFrame` ([Frame](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/include/mitsuba/core/frame.h)) -- Shading frame. Constructed using single vector, tangent and normal vectors or other orthonormal vector
        * `toLocal()` -- Convert from world coordinates to local coordinates
        * `toWorld()` -- Convert from local coordinates to world coordinates
        * `cosTheta(), sinTheta(), tanTheta(), sinPhi(), cosPhi()`
      * `wi` (Vector) -- Incident direction in the local shading frame
      * `uv` (Point2) -- UV surface coordinates. Used in texture evaluation (see below)
      * other 
    * `sampler` (Sampler) -- Some BSDF implementations can significantly improve the quality of their importance sampling routines when having access to extra random numbers. This attribute provides a means of providing this capability to the BSDF.
      * [sampler.h](https://github.com/mitsuba-renderer/mitsuba/blob/master/include/mitsuba/render/sampler.h), [sampler.cpp](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/src/libbidir/rsampler.cpp), [random.h](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/include/mitsuba/core/random.h)
    * `wi` (Vector) -- Normalized incident direction in local coordinates (point away from the scattering event)
    * `wo` (Vector) -- Normalized outgoing direction in local coordinates (point away from the scattering event)
    * `mode` (ETransportMode) --  Transported mode (radiance or importance). Required for rendering with nonreciprocal BSDFs such as transmission through a dielectric material
    * other: `eta` (IOR), typeMask (BSDF component types that should be sampled/evaluated), component (BSDF component index that should be sampled/evaluated), etc.

### Spectrum NormalMapMicrofacetDefault::sample(BSDFSamplingRecord bRec)
* Get perturbed normal `wp` by sampling normal map (local?). Check the validity of perturbed normal.
* Initialise intersection data `perturbed_wp` with intersection data from `bRec.its`. Set shading and geometric frame to frame built on `wp`.
* Calculate tangent `wt` from `wp` and transform to world using `bRec.its.to_world()`
* For some reason `bRec` contains `wi` (and not `wo`?) and `wo` is calculated by `sample()`
* ray intersects facet with `wp` if `bRec.sampler->next1D() < lambda_p(wp, bRec.wi)`. NOTE: `bRec.sampler->next1D()` is just a random number (see `NormalMapMicrofacet::sample()` implementation)
  * sample `wp` facet BRDF (again, they are using incoming direction `wi`)
  * if sampling succeded and sampled direction is shadowed `bRec.sampler->next1D() > G1_`, add shadow term contribution
* otherwise ray intersects `wt`
  * reflect on `wt`
  * sample `wp`
  * add shadow term contribution
* return outgoing direction 

### General notes
* Perturbed normal is calculated using `Texture::eval(Intersection its, bool filter)` defined in [src/librender/texture.cpp](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/src/librender/texture.cpp) and [include/mitsuba/render/texture.h](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/include/mitsuba/render/texture.h)
  * Return the texture value at its, filtered or not.
  * Function is using intersection uv parameter for evaluating `MipMap::eval(uv)` defined in [include/mitsuba/render/mipmap.h](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/include/mitsuba/render/mipmap.h)
  * sampled texture value is returned as linearRGB (range [0,1]) which is then transfered to normal vector in range [-1,1] (`normalize(2.f * wp - Vector(1.f))`).
  * resulting normal vector should be in local space.


### Spectrum NormalMapMicrofacetDefault::eval(BSDFSamplingRecord, )
* Acquire perturbed facet direction `wp` from normal map (given in constructor). **NOTE:** Appleseed already contains the information of perturbed normal in `local_geometry.m_shading_point.get_shading_normal()` because OSL perturbes normal according to bump or normal map before BRDF evaluation (that is, it is already sent for evaluation).
* Verificate if microfacet base normal mapping is required. If not, simply evaluate given BRDF with given parameters (BSDFSamplingRecord) and return.

**Evaluation of i -> p -> o path**
* Prepare data for input BRDF evaluation:
  * `bsdfsamplingrecord`:
    * `its` (Intersection)
      * `geoFrame` <- frame constructed using (world) `wp` 
      * `shFrame` <- frame constructed using (world) `wp` 
      * `wi` <- transformed input `wi` regarding to frame constructed using (world) `wp` 
    * `wo` (Vector)
      * `wo` <- transformed input `wo` regarding to frame constructed using (world) `wp`
    * **NOTE:** modification of data for input BRDF evaluation in Appleseed is actually not required because `local_geometry` already contains perturbed frames!
* Prepare data for `lambda_p(wp, wi)` evaluation (probability that `wi` intersectes perturbed facet)
  * `wp` <- sampled from normal map above
  * `wi` <- input `wi`
* Prepare data for `G1(wp, w)` evaluation (shadow term evaluation)
  * `wp` <- sampled from normal map above
  * `w` <- input `wo`
* Evaluate term for i -> p -> o path (first line eq23)

**Evaluation of i -> p -> t -> o path**
* Prepare data for input BRDF evaluation:
  * `bsdfsamplingrecord`:
    * `its` (Intersection)
      * `geoFrame` <- frame constructed using (world) `wp` 
      * `shFrame` <- frame constructed using (world) `wp` 
      * `wi` <- transformed input `wi` regarding to frame constructed using (world) `wp` 
    * `wo` (Vector)
      * `wo_refl` <- `normalize(input.wo - 2.0f * dot(input.wo, wt_) * wt_)` where `wt_` is world tangent calculated from `wp` (`normalize(Vector(-wp.x, -wp.y, 0.f))`)
      * `wo` <- transformed `wo_refl` regarding to frame constructed using (world) `wp`
* Prepare data for `lambda_p(wp, wi)` evaluation (probability that `wi` intersectes perturbed facet)
  * `wp` <- sampled from normal map above
  * `wi` <- input `wi`
* Prepare data for `G1` evaluation (shadow term evaluation)
  * `wp` <- sampled from normal map above
  * `w` <- input `wo`
* Prepare data for not shadowed wp (1.0 - G1)
  * `wp` <- sampled from normal map above
  * `w` <- `normalize(input.wo - 2.0f * dot(input.wo, wt_) * wt_)` where `wt_` is world tangent calculated from `wp` (`normalize(Vector(-wp.x, -wp.y, 0.f))`). Resulting direction is transformed to local using input shFrame!
* Evaluate term for i -> p -> t -> o path (second line eq23)

**Evaluation of i -> t -> p -> o path** 
* Prepare data for input BRDF evaluation:
  * `bsdfsamplingrecord`:
    * `its` (Intersection)
      * `geoFrame` <- frame constructed using (world) `wp` 
      * `shFrame` <- frame constructed using (world) `wp` 
      * `wi` <- transformed input `wi` regarding to frame constructed using (world) `wp` 
    * `wi` <- `normalize(wi - 2.0f * dot(wi, wt_) * wt_)` and transformed to local perturbed frame.
    * `wo` (Vector)
      * `wo` <- transformed input `wo` regarding to frame constructed using (world) `wp`
* Prepare data for `lambda_p(wp, wi)` evaluation (probability that `wi` intersectes perturbed facet)
  * `wp` <- sampled from normal map above
  * `wi` <- input `wi`
* Prepare data for `G1(wp, w)` evaluation (shadow term evaluation)
  * `wp` <- sampled from normal map above
  * `w` <- input `wo`
* Evaluate term for i -> t -> p -> o path (thrid line eq23)

Sum the evaluated parts and return.

**NOTE:** All the evaluations use the same `BRDF`(input), `lamda_p(wi)` and `G1(wp, w)` explained below.

### Float NormalMapMicrofacetDefault::pdf(BSDFSamplingRecord bRec)
* `wp` <- vector sampled from normal map. Local? Outward? (Appleseed: `local_geometry.shading_point.get_shading_normal()`)
* `bRec.wi == wi_local` <- Normalized incident direction in local coordinates (point away from the scattering event). (Appleseed: `incoming` (input to `BSDF::evaluate_pdf()`, world space, pointing outward) therefore `local_geometry.shading_point.get_shading_basis().transform_to_local(incoming)`)
* `bRec.wo == wo_local` <-  Normalized outgoing direction in local coordinates (point away from the scattering event). (Appleseed: `outgoing` (input to `BSDF::evaluate_pdf()`, world space, pointing outward) therefore `local_geometry.shading_point.get_shading_basis().transform_to_local(outgoing)`). perturbed_basis?
* `wi_global` <- `bRec.its.toWorld(bRec.wi)` (world, outward, incoming direction). (Appleseed: `incoming` (input to `BSDF::evaluate_pdf()`, world space, pointing outward)
* `wo_global` <- `bRec.its.toWorld(bRec.wo)` (world, outward, outgoing direction). (Appleseed: `outgoing` (input to `BSDF::sample()`, world space, pointing outward)
* `perturbed_wp` <- `Intersection` data initialized from given `BSDFSamplingRecord bRec` with exception:
  * `perturbed_wp.shFrame` <- `frame_wp` (Appleseed local_geometry.set_shading_basis(basis))
  * `perturbed_wp.geoFrame` <- `frame_wp` (Appleseed local_geometry.set_shading_basis(basis))
    * where `frame_wp` is `Frame` constructed using `wp` (which is transformed to world using `bRec.intersection.to_world()`) 
    * NOTE: this step is not needed in Appleseed because local_geometry already contains perturbed normal and shading basis around this normal
* `probability_wp` <- `lambda_p(wp, wi_local)` (Appleseed: implement lambda_p)
* wt_ <- tangent constructed from wp: normalize(Vector(-wp.x, -wp.y, 0.f)) and transformed to world using bRec.to_world(). Appleseed: `basis(local_geometry.get_geom_normal).to_world(wt)`
* `woReflected` <- `normalize(wo - 2.0f * dot(wo, wt_) * wt_)`
* `wiReflected` <- `normalize(wi - 2.0f * dot(wi, wt_) * wt_)`

**Path: i -> p -> o** (if probability_wp > 0)
* `queryWp` <- BSDFSamplingRecord constructed using `perturbed_wp`, `perturbed_wp.to_local(wi_global)` and `perturbed_wp.to_local(wo_global)` (Appleseed: this step is not needed because local_geometry already contains data from `perturbed_wp` and `incoming` and `outgoing` are transformed to local in `microfacetBRDFhelper`)

probability_wp * nested_brdf->pdf(queryWp) * G1(wp, wo_local)

**i -> p -> t -> o** if (dot(wo, wt_) > 1e-6)
* `queryWpt` <- BSDFSamplingRecord constructed using `perturbed_wp`, `perturbed_wp.to_local(wi_global)` and `perturbed_wp.to_local(woReflected)`

probability_wp * nested_brdf->pdf(queryWpt) * (1- G1(wp, bRec.its.toLocal(woReflected))

**i -> t -> p -> o** if (probability_wp < 1.f && dot(wi, wt_) > 1e-6)
* `queryWtp` <- BSDFSamplingRecord constructed using `perturbed_wp`, `perturbed_wp.to_local(wiReflected)` and `perturbed_wp.to_local(wo_global)`

(1.f - probability_wp) * nested_brdf->pdf(queryWtp);

### Shadow term G1
`G1` calculates the fraction of micrfacets with normal wm visible from wi. Eq 13
* `cosTheta_wp` where theta is angle between `wp` and `wg`
* `costTheta_w` - where theta is angle between `w` and `wg`. `w` is usually outgoing.
* `w_dot_wp = dot (w, wp)`
* `w_dot_wt = dot (w, wt)`
* `sinTheta_wp` where theta is angle between `wp` and `wg`
* return `min(1, max(0, cosTheta_wp) * max(0, costTheta_w) / (w_dot_wp * w_dot_wt + sinTheta_wp))`
 * From eq 13 to code, step by step: https://github.com/lorentzo/GSOC-Appleseed/blob/master/shadow.pdf

### lambda term 
`lambda_p(wp, wi)` calculates the probability of intersection of perturbed facet if incident direction is wi. This is combination of eq 8, eq 6 and eq 7.
* calculate `wi_dot_wp = dot(wi, wp)`
* calculate `wt_dot_wi = dot (wt, wi)` where wt is calculated from wp: `normalize(Vector(-wp.x, -wp.y, 0.f))`
* calculate `sintTheta_wp = sinTheta(wp)` where theta is angle between `wg` and `wp`.
* return `wi_dot_wp / (wi_dot_wp + wt_dot_wi * sintTheta_wp)`
* equations from paper to code step by step: https://github.com/lorentzo/GSOC-Appleseed/blob/master/lambda.pdf