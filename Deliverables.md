## Deliverables

#### Minimal
* Design and construction process of microfacet BRDF with continuous and discrete microfacet distribution of normals. This will be done as documentation which will contain detailed explanations, steps, problems and solutions. This can be used for further research and development of microfacet BRDFs.
* New microfacet BRDF:
  * Containing discrete distribution of normals.
  * Support for arbitary normal maps which define distribution of microfacet normals.
  * Support for arbitrary, per facet, BRDF.
  * Single-scattering.
  * Usable from OSL as closure.
* Unit tests:
  * Microfacet BRDF components.
* Test scenes:
  * Eye candy scenes with different normal maps and per-facet BRDFs.

#### Additional
* New microfacet BRDF should support multiple-scattering, next to single-scattering.
* Refactoring of existing test scenes and unit tests for improved normal mapping.