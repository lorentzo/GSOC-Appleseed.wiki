
## Minimal contributions

* Microfacet based normal mapping makes sense only for several BRDFs that exist in Appleseed (discussion with Est). Those BRDFs are: 
  * `metalBRDF` (which is using specularBRDF, and microfacetBRDFhelper (for gloss)), 
  * `specularBRDF` (which is using specularBRDFhelper),
  * `glossyBRDF` (which is using microfacetBRDFhelper).
* Therefore implementation of Microfacet based normal mapping will be enhancing those models (not necessary creating new BRDF which accepts normal map and BRDF).
* Example: User will be able to decide if `metalBRDF` is going to use microfacet based normal mapping or not. If true, microfacet based normal mapping will be used to influence the `sample()`, `evaluate()` and `evaluate_pdf()`. This will be implemented using the `keyword`.
* Those models will be modified using 2nd order scattering model with a specular tangent.
* Code in those models will be easily generalizable to other (new) BRDFs.

* Design and construction process of microfacet BRDF with continuous and discrete microfacet distribution of normals. This will be done as documentation which will contain detailed explanations, steps, problems and solutions. This can be used for further research and development of microfacet BRDFs.

* BRDF modification of existing BRDF will:
  * Contain discrete distribution of normals.
  * Support for arbitrary normal maps which define the distribution of microfacet normals.
  * Support for arbitrary, per facet, BRDF.
  * Be usable from OSL as closure.

* Testing:
  * Microfacet BRDF components.
  * Basis modifier test scenes: eye candy scenes with different normal maps and per-facet BRDFs.

## Additional contributions
* Depending on the decision, additional contribution will be one (or more) of the following:
  * Higher orders scattering model modification of `metalBRDF`.
    * Code will be easily generalizable to other BRDFs.
  * Modification of other specific BRDFs (e.g. plastic)
  * Creating general microfacet based normal mapping helper that can be included in arbitrary BRDF.
  * Refactoring of existing test scenes and unit tests for improved normal mapping.