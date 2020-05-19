### Monday
* work on my phd

### Tuesday
* Investigating `NormalMapMicrofacetDefault::pdf` results [here](https://github.com/lorentzo/GSOC-Appleseed/wiki/MITSUBA-NormalMapMicrofacetDefault-implementation-analysis).
* Implementing NormalMapMicrofacetDefault in `metalBRDF` (`evalute` and `pdf`), [results](https://github.com/lorentzo/appleseed/blob/metalBRDF_mod_microfacet_normal/src/appleseed/renderer/modeling/bsdf/metalbrdf.cpp). 
* Investigating and starting implementing `NormalMapMicrofacetDefault::sample()` in `metalBRDF`.
  * Problems: 
    * `bRec.sampler->next1D() < lambda_p(wp, bRec.wi)` what does it means? How to get next1 in appleseed?
    * `Vector wr = -bRec.its.toWorld(bRec.wi);` wi (incoming) is not given in appleseed sample(), only outgoing is provided.
    * `bRec.sampler->next1D() > G1_` what does it means? How to get next1 in appleseed?
* Further work:
  * Testing `metalBRDF::evaluate()` and `metalBRDF::evaluate_pdf()`. Can it be done without `metalBRDF::sample()`?
  * Investigating and implementing `NormalMapMicrofacetDefault::sample()` in `metalBRDF::sample()`.
  