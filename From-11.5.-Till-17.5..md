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