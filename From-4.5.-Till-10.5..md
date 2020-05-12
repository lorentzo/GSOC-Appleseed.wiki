### Monday
* Accepted students announced. My mentor is Lars.
* Short meeting with Lars. Discord will be the main communication medium.

### Tuesday
* Google Summer of code reading "next steps".
* Meeting with Lars.
* Discord channels for GSOC projects are opened.
* Setting up Journal repository.

### Wednesday
* Investigating paper: Microfacet based Normal Mapping for Robust Monte Carlo Path Tracing. Schussler, Heitz, Hanika, Dachbacher in more detail.
  * This paper is fundamental for my project. Project refinement should be done based on it.
  * Results are [here](https://github.com/lorentzo/GSOC-Appleseed/wiki/Paper:-Microfacet-based-Normal-Mapping-for-Robust-Monte-Carlo-Path-Tracing.-Schussler,-Heitz,-Hanika,-Dachbacher)
* Figuring out the connection between OSL interface in `appleseed/src/appleseed.shaders/` and C++ implementations in: `appleseed/src/appleseed/renderer/modeling/bsdf/`. On Discord channel gsoc-normal-mapping will be more information available.
  * This connection is fundamental for the project so minimal working example is required.
  * Results are [here](https://github.com/lorentzo/GSOC-Appleseed/wiki/BRDF:-From-C-----to-OSL)

### Thursday
* Work on phd.
* Adding project plan, deliverables and implementation details to wiki. Further refinement required.
  * [Project plan](https://github.com/lorentzo/GSOC-Appleseed/wiki/Project-Plan) and [deliverables](https://github.com/lorentzo/GSOC-Appleseed/wiki/Deliverables)
* Design discussion for microfacet based normal mapping (Discord: gsoc-normal-mapping).
  * Results are [here](https://github.com/lorentzo/GSOC-Appleseed/wiki/Microfacet-based-normal-mapping-design)

### Friday
* Investigating paper: Microfacet based Normal Mapping for Robust Monte Carlo Path Tracing. Schussler, Heitz, Hanika, Dachbacher in more detail.
  * Results are [here](https://github.com/lorentzo/GSOC-Appleseed/wiki/Paper:-Microfacet-based-Normal-Mapping-for-Robust-Monte-Carlo-Path-Tracing.-Schussler,-Heitz,-Hanika,-Dachbacher)
* Refining project plan. Refining C++ to OSL plan.
  * [Project plan](https://github.com/lorentzo/GSOC-Appleseed/wiki/Project-Plan), [C++ to OSL](https://github.com/lorentzo/GSOC-Appleseed/wiki/BRDF:-From-C-----to-OSL)
* Meeting with Lars, conclusions:
  * Get to know the code philosophy behind the appleseed BxDF parts and "connection to OSL".
  * Get the minimal example going, using a "BRDF within a BRDF" (however that may look like in appleseed).
  * Solve the "no random walk availability" issue. I think this 2nd scattering model where tangent facet has specular BRDF is a good way to go. Because that is the multiple scattering but it is not the "inifinite" order. 
* Investigating Appleseed BSDF and OSL design. Discussing microfacet_normal_mapping design with Est.
  * [Results](https://github.com/lorentzo/GSOC-Appleseed/wiki/Microfacet-based-normal-mapping-design)