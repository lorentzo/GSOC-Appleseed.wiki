### Monday
* work on my phd

### Tuesday
* Investigating `NormalMapMicrofacetDefault::pdf` results [here](https://github.com/lorentzo/GSOC-Appleseed/wiki/MITSUBA-NormalMapMicrofacetDefault-implementation-analysis).
* Implementing NormalMapMicrofacetDefault in `metalBRDF` (`evalute` and `pdf`), [results](https://github.com/lorentzo/appleseed/blob/metalBRDF_mod_microfacet_normal/src/appleseed/renderer/modeling/bsdf/metalbrdf.cpp). 
* Investigating and starting implementing `NormalMapMicrofacetDefault::sample()` in `metalBRDF`.
  * Problems: 
    * `bRec.sampler->next1D() < lambda_p(wp, bRec.wi)` what does it means? How to get next1 in appleseed? (Solved: `sampling_context.next2<float>()`)
    * `Vector wr = -bRec.its.toWorld(bRec.wi);` wi (incoming) is not given in appleseed sample(), only outgoing is provided.
    * `bRec.sampler->next1D() > G1_` what does it means? How to get next1 in appleseed?
* Further work:
  * Testing `metalBRDF::evaluate()` and `metalBRDF::evaluate_pdf()`. Can it be done without `metalBRDF::sample()`? 
  * Investigating and implementing `NormalMapMicrofacetDefault::sample()` in `metalBRDF::sample()`.

### Wednesday
* Investigating `NormalMapMicrofacetDefault::sample()`, [result](https://github.com/lorentzo/GSOC-Appleseed/wiki/MITSUBA-NormalMapMicrofacetDefault-implementation-analysis)
  * Problem: why is `input` direction given? Shouldn't the `outgoing` direction be given for `sample()`?
  * how is random sampling number (`bRec.sampler->next1D()`) connected to probability of perturbed facet intersection (`lambda`) or shadowing (`G`)?
* Implementation of microfacet based normal mapping as modification to `metalBRDF::sample()` only for specular case (specularHelper) and BRDF value, [code](https://github.com/lorentzo/appleseed/blob/metalBRDF_mod_microfacet_normal/src/appleseed/renderer/modeling/bsdf/metalbrdf.cpp)
  * todo: modification of `metalBRDF::sample()` for specular case (specularHelper) for pdf.
  * todo: modification of `metalBRDF::sample()` for glossy case (microfacetHelper) for value and pdf.

### Thursday
* Compiling code, fixing bugs. Code: [code](https://github.com/lorentzo/appleseed/blob/metalBRDF_mod_microfacet_normal/src/appleseed/renderer/modeling/bsdf/metalbrdf.cpp)
  * Problems:
    * use Vector3f or Vector3d?
* Invesigation of `local_geometry`. Tomorrow I will update the findings.  
* mitsuba: sample() with incoming direction?

### Friday
* Further testing code (fixing compilation bugs).
  * Problem: is `local_geometry` used in the right way?
    * further explore local_geometry: meaning that the rendering process should be understood better.
* Running tests for metalBRDF basis modification: https://github.com/appleseedhq/appleseed/tree/master/sandbox/tests/test%20scenes/basis%20modifiers/ref (test 18 and test 19)
  * tests are using the unidirectional path tracer,
  * tests are using `BSDF::sample()` and `BSDF::evaluate()`. That means I have to get back to implementation/modification of `metalBRDF::sample()` for microfacet based normal mapping
  * BSDF::evaluate() and works fine (as far as I can tell)
  * Using normal maps for basis modification would be a good idea.
  * Getting geometry and normal map from the authors seems like a good idea.
  * What is the ground truth in given tests? That is, if normal mapping is troublemaker, I can not compare it to existing tests.
* Further implementating/modifying of metalBRDF::sample(), [code](https://github.com/lorentzo/appleseed/blob/metalBRDF_mod_microfacet_normal/src/appleseed/renderer/modeling/bsdf/metalbrdf.cpp)
  * Appleseed `metalBRDF::sample()` is given outgoing direction. It calculates pdf, BSDF value and incoming direction which is calculated using sample generator ([glossy, microfacethelper case](https://github.com/appleseedhq/appleseed/blob/890575a566c975a3bf21b884c9bdadf18e392196/src/appleseed/renderer/modeling/bsdf/microfacethelper.h#L112) or law of reflection (specular, specularhelper case)
  * Therefore microfacet modification should be applied both to pdf and BRDF value.
* Meeting with mentor:
  * finish `metalBRDF::sample()` modification for 2nd order scattering
  * use normal maps for basis modification while testing (ask authors about the geometry and the maps)
  