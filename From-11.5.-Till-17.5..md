### Monday
* Working on my phd

### Tuesday
* Investigating metalBRDF and its registration as OSL closure. [Results](https://github.com/lorentzo/GSOC-Appleseed/wiki/metalBRDF-analysis)
  * Basic building blocks for microfacet based normal mapping implementation (2nd scattering order, specular tangent facet eq23 from [microfacet based normal mapping paper](https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/)):
    * `local_geometry` - contains shading vectors
    * MicrofacetBRDFHelper::sample(), SpecularBRDFHelper::sample() in metalBRDF::sample() - facet BRDF
    * MicrofacetBRDFHelper::evalute() in metalBRDF::evaluate() - facet BRDF
    * MicrofacetBRDFHelper::pdf() in metalBRDF::pdf()  - facet BRDF
* Updating microfacet based normal mapping design. [Resluts](https://github.com/lorentzo/GSOC-Appleseed/wiki/Microfacet-based-normal-mapping-design)
* Investigating implementation and derivation of 2nd order scattering microfacet based normal mapping with specular tangent facet from [microfacet based normal mapping paper](https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/)
* Investigating rendering process (BSDF invocation). [Results](https://github.com/lorentzo/GSOC-Appleseed/wiki/Rendering-process)
  * how is physical surface shader used?
  * Why shading engine only uses diagnostic surfae shader?
* Further work:
  * Implementation and derivation of 2nd order scattering microfacet based normal mapping with specular tangent facet from [microfacet based normal mapping paper](https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/)
  * Understand `local_geometry` data.

### Wednesday
* working on my phd

### Thursday
* Comparing 2nd order scattering model (with specular tangent facet) from [microfacet based normal mapping paper](https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/) and its source code (evaluate function) available in MITSUBA with metalBRDF (evaluate function) in appleseed.   
  * General steps of NormalMapMicrofacetDefault (evaluate function) implementation in MITSUBA:
    * perturbed facet BRDF and normal map are given as parameters to NormalMapMicrofacetDefault class, NormalMapMicrofacetDefault::evaluate() requires information such as incoming and outgoing direction 
    * Perturbed normal is sampled from the normal map
    * Shading and geometric frame are built around perturbed normal
    * incoming direction is perturbed using built frame
    * outgoing direction is perturbed using built frame  
    * This perturbed shading information is used to in given BRDF evaluation
    * This perturbed shading information is used to calculate masking function as well as the probability of intersection.
  * Implementation idea for metalBRDF::evaluate() in Appleseed:
    * Using `local_geometry` we can access to shading normal and perform perturbations as above and then use this perturbed local_geometry and incoming and outgoing directions to evaluate microfacetBRDFhelper.
* Further refining the big picture of rendering process [results](https://github.com/lorentzo/GSOC-Appleseed/wiki/Rendering-process)

### Friday:
* Investigating `local_geometry` components from `BSDF.h`, [result](https://github.com/lorentzo/GSOC-Appleseed/wiki/metalBRDF-analysis).
  * `shading_point` (ShadingPoint) and `shading_basis` (Basis), `geometric_normal` (Vector3f)
  * I think that `local_geometry.shading_point` contains all the information (geometric normal, shading normal, basis) for implementing the microfacet based normal mapping.
* Investigating MITSUBA implementation of `MicrofacetBasedNormalMappingDefault`, [result](https://github.com/lorentzo/GSOC-Appleseed/wiki/MITSUBA-NormalMapMicrofacetDefault-implementation-analysis)
  * MicrofacetBasedNormalMappingDefault behaves like any other BRDF: sample(), pdf(), eval().
  * It uses `BSDFSamplingRecord` which contains all the data for BRDF sampling and evaluating. This information corresponds to data, local_geometry, incoming, outgoing in Appleseed implementation of BRDF sampling/evaluating.
  * `MicrofacetBasedNormalMappingDefault` requires BRDF and normal map. While in this implementation perturbed normal from normal map must be used during given BRDF evaluation, in Appleseed local_geometry already contains that data!
  * Investigating `MicrofacetBasedNormalMappingDefault::eval()` in detail. It seems that little information (only input/output direction) is changed for given BRDF evaluation. Most of the work is done by shadow and lambda term.
* Meeting with Lars:
  * investigate `MicrofacetBasedNormalMappingDefault::sample()` and `MicrofacetBasedNormalMappingDefault::pdf()` and eq 23 from the paper.
  * modify `metalBRDF::evaluate()`, `metalBRDF::sample()` and `metalBRDF::evaluate_pdf()` as learned from `MicrofacetBasedNormalMappingDefault`
  * test modified metalBRDF
  * modify other BRDFs (glossy, specular) or go to the higher level scattering (MicrofacetBasedNormalMappingDefault is 2nd order scattering model with specular facet)
  * Contribution change:
    * minimal is 2nd order scattering model
    * modifying existing BRDFs instead of creating new ones 