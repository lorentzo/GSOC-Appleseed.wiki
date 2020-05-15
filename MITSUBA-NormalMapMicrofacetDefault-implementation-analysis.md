NormalMapMicrofacetDefault (supplemental code) inherits BSDF in [BSDF.h](https://github.com/mitsuba-renderer/mitsuba/blob/1fd0f671dfcb77f813c0d6a36f2aa4e480b5ca8e/include/mitsuba/render/bsdf.h) and behaves like any other BRDF by implementing:
* `sample()` -- Sample the BSDF and return the importance weight (the value of the BSDF divided by the probability density of the sample, multiplied by the cosine foreshortening factor when a non-delta component is sampled). When the probability density is not explicitly required, this function should be preferred
* `sample()` -- similar as above but used when probability density is explicitly required
* `eval()` -- Evaluate the BSDF f(wi, wo) or its adjoint version f^{*}(wi, wo). Query the BSDF as a whole or pick out individual components. When querying a smooth (i.e. non-degenerate) component, it already multiplies the result by the cosine foreshortening factor with respect to the outgoing direction.
* ``pdf()`` -- Compute the probability of sampling bRec.wo (outgoing) (given bRec.wi (incoming)). Probability density that would result when supplying the same BSDF query record to the sample() method. 

### General Parameters
* `BSDFSamplingRecord` defined in BSDF.h. It can be constructed with Intersection data, Sampler data, outgoing vector, incoming vector. It contains following data which is used for BSDF sampling and evaluation: