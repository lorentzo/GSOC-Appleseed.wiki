
#### Minimal
* Microfacet based normal mapping makes sense only for several BRDFs that exist in Appleseed (discussion with Est). Those BRDFs are: 
  * `metalBRDF` (which is using specularBRDF, and microfacetBRDFhelper (for gloss)), 
  * `specularBRDF` (which is using specularBRDFhelper),
  * `glossyBRDF` (which is using microfacetBRDFhelper).
* Therefore implementation of Microfacet based normal mapping will be enhancing those models (not necessary creating new BRDF which accepts normal map and BRDF).
* Example: User will be able to decide if `metalBRDF` is going to use microfacet based normal mapping or not. If true, microfacet based normal mapping will be used to influence the sample(), evaluate() and evaluate_pdf().
* Design and construction process of microfacet BRDF with continuous and discrete microfacet distribution of normals. This will be done as documentation which will contain detailed explanations, steps, problems and solutions. This can be used for further research and development of microfacet BRDFs.
* New microfacet BRDF/modification of existing BRDF applicable:
  * Containing discrete distribution of normals.
  * Support for arbitary normal maps which define distribution of microfacet normals.
  * Support for arbitrary, per facet, BRDF.
  * Single-scattering, 2nd order scattering model.
  * Usable from OSL as closure.
* Unit tests:
  * Microfacet BRDF components.
* Test scenes:
  * Eye candy scenes with different normal maps and per-facet BRDFs.

#### Additional
* New microfacet BRDF should support multiple-scattering, next to single-scattering.
* Refactoring of existing test scenes and unit tests for improved normal mapping.