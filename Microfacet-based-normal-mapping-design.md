Microfacet based normal mapping introduces a change of paradigm where normal from normal map is used to perturb the microfacet normal rather than shading normal.

### Notes:

##### 8.5.2020.
* Generally, we would need multiple scattering (which is solved using random walk here) for energy conservation. But there is a specific case that is quite interesting for us. If we use specular BRDF for the tangent facet and decide on 2n order scattering we can have an analytical model. Which is really good. This is something I would like to build on.
*The whole concept of this microfacet normal mapping model is that it serves as a wrapper around arbitrary BRDF and normal map. Because the analytical model I mentioned above, for evaluation requires a facet BRDF which is actually the BRDF provided by the user.
*Of course, this model can be extended to "infinite" multiple scattering which is then completely energy conserving. But this requires figuring out some other way of performing multiple scattering rather than a random walk.
*But I would like to start with this 2nd order scattering model where tangent facet has specular BRDF because it is analytical and simpler. The authors have also recommended that one.

* The steps for implementing this minimal working example are [here](https://github.com/lorentzo/GSOC-Appleseed/wiki/BRDF:-From-C-----to-OSL). I am proposing actually creating certain wrapper (it seems logical for now) which is actually BRDF but for evaluation is using some other BRDF which is provided by the user (this is the facet BRDF).
* I am not so sure now if this is the best way or is it in Appleseed philosophy to do something like that.
* All existing BSDFs in renderer/modeling/BSDF are evaluated "directly" that is when e.g. sample() is called then the implemented BSDF (let's say it is microfacet based) has its own distribution of normals, fresnel, masking and so on that can be evaluated. But in this case, the BRDF in my project for evaluation requires another BRDF because the facets of the microfacet surface are not "perfect mirrors" like it is usually with microfacet BRDFs but both facets have "more complex" BRDF that needs to be evaluated.
* Heitz (one of the authors of the paper) did some nice review of microfacet BRDF construction. I am not sure if I am going to read in more depth now, but it might help. This review is referenced in project proposal. Heitz, E. (2014). Understanding the masking-shadowing function in microfacet-based BRDFs.
* The main idea is that microfacet based normal mapping BRDF is a wrapper over user-provided normal map and BRDF. Therefore it can not be implemented as a modification for specific BRDF.
* If the user wants to use e.g. metalBRDF and normal map. Then the user should use an additional entity that is actually microfacet based normal mapping wrapper. This entity can be seen as an OSL node from the user perspective that requires input from metalBRDF and normal map (at least). The output of this entity is a normal mapped surface with metal appearance.
* From a developer perspective, this wrapper is helper defined in renderer/modeling/BSDF, extends BSDF and it is registered as OSL closure with metalBRDF input and normal map (at least). Evaluation of this wrapper is the same as for any existing BSDF, but internally it is using metalBRDF (in this case), evaluator.
* This design as a wrapper makes sense to me because any kind of desired BRDF can be inputted. In this example, I used metalBRDF, but it can be any BRDF. Also, on the outside, it behaves like any other BRDF while internally is using evaluated values from inputted BRDF.

### User perspecive
From the user perspective, microfacet based normal mapping is a wrapper over:
* normal map (or derivations),
* arbitrary BRDF.

In an OSL nodding environment microfacet based normal mapping model would accept at least normal map and BRDF as input.

### Developer perspective
