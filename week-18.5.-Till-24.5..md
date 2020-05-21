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
  