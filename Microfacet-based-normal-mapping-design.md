Microfacet based normal mapping introduces a change of paradigm where normal from normal map is used to perturb the microfacet normal rather than shading normal.

### Notes:

##### 12.5.2020
* Comparing to supplemental code for microfacet based normal mapping [here](https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/), microfacet based normal mapping is done for sample(), evaluate(), evaluate_pdf().
* Plan is to modify metalBRDF:
  * Modify sample(), evaluate(), evaluate_pdf()
  * Modification should use `local_geometry` information which contains geometric normal, shading basis (shading normal) and shading point data.
  * First add microfacet based normal mapping keyword, and if keyword is activated:
    * Use micrfocet based normal mapping case in sample(), evaluate() or evaluate_pdf()

##### 8.5.2020.
* Generally, we would need multiple scattering (which is solved using random walk here) for energy conservation. But there is a specific case that is quite interesting for us. If we use specular BRDF for the tangent facet and decide on 2nd order scattering we can have an analytical model. Which is really good. This is something I would like to build on.
*Of course, this model can be extended to "infinite" multiple scattering which is then completely energy conserving. But this requires figuring out some other way of performing multiple scattering rather than a random walk.
* I would like to start with this 2nd order scattering model where tangent facet has specular BRDF because it is analytical and simpler. The authors have also recommended that one.
* The steps for implementing this minimal working example are [here](https://github.com/lorentzo/GSOC-Appleseed/wiki/BRDF:-From-C-----to-OSL). 
* Discussion with Est:
  * Materials available in Appleseed: https://appleseed.readthedocs.io/projects/appleseed-maya/en/master/shaders/shaders.html#materials
  * We have keyword params for closures: https://github.com/appleseedhq/appleseed/blob/master/src/appleseed.shaders/as_osl_extensions.h.in#L88
  * I suggest adding a keyword param to enable microfacet normal mapping to as_metal and as_glossy (check closure.h and closure.cpp) and then work from there
  * I think that normal mapping only applies to glossy and metal. We don't plan to add many BSDFs and for sure some legacy ones will be removed sooner or later
  * Current state of BSDFs: 
    * ashikmin and blinn are legacy models, we don't use it in practice
    * bsdfblend and bsdfmix are not used
    * kelemen is another legacy model
    * plastic we use when converting scenes from mitsuba, but there are better ways to do it in OSL, so we don't use it much
    * sheen is going to be replaced by a new layered sheen BRDF
    * the specular brdf is used as a special case when you set roughness to zero in metal and glossy
    * We can add some new things to some model, like iridescence or hazy gloss to microfacet models but I don't think we need many more BSDFs. Having too many is painful for users and for us if we want to run on the GPU at some point.
* Those are some great points by Est! Note how this differs from "wrapping" workflow presented in the paper.

### metalBRDF::evaluate()
**i -> p -> o** 
* `MicrofacetBRDFHelper<GGXMDF>::evaluate`
  * shading frame with perturbed normal `wp` from normal map
    * local_geometry already contains perturbed normal `wp` and shading basis (frame) built around `wp`
  * `incoming` in perturbed shading frame (basis)
    * `MicrofacetBRDFHelper` uses `local_geometry` with given `incoming` to obtain this
  * `outgoing` in perturbed shading frame (basis)
    * `MicrofacetBRDFHelper` uses `local_geometry` with given `outgoing` to obtain this


### User perspecive
From the user perspective, microfacet based normal mapping is a keyword in metalBRDF of glossyBRDF (see discussion 8.5.2020.). Normal mapping is then performed internally.

### Developer perspective
Once microfacet_based_normal mapping keyword is on. Part of the code for microfacet mapping is activated.