Microfacet based normal mapping introduces a change of paradigm where normal from normal map is used to perturb the microfacet normal rather than shading normal.

### Notes:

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
* Those are some great points by Est! Note how this differs from "wrapping" workflow presented in the paper.

### User perspecive
From the user perspective, microfacet based normal mapping is a keyword in metalBRDF of glossyBRDF (see discussion 8.5.2020.). Normal mapping is then performed internally.

### Developer perspective
Once microfacet_based_normal mapping keyword is on. Part of the code for microfacet mapping is activated.