### Monday
* Further investigating why is `metalBRDF::evaluate()` not called for black pixels.
  * In theory that can be explained because of normal map. But currently the `evalute()` is not invoked at all.
  * Steps:
> 1. Position on master branch. By doing this I want to show that my modification is not the part of the problem.
> 2. Download the test scene and dependencies I am sending below. Put geometry in _geometry folder and normal map in sources folder Note: further steps can be also achieved with the existing test scenes available in my branch.
> 3. in renderer/kernel/lighting/materialsampler.cpp, BSDFSampler::evaluate() put checkpoint (also message using RENDERER_LOG_INFO("in BSDFSampler::evaluate()")) will do the job). This function is only calling m_bdsf.evaluate() -- in our case metalBRDF::evaluate() should be called.
> 4. in renderer/modeling/bsdf/metalBRDF.cpp, metalBRDF::evalute() put checkpoint (also message using RENDERER_LOG_INFO("in metalBRDF::evalute()")) will do the job).
> 5. use ./appleseed.cli <path_to_test_scene> -s 1 -t 1 -w 615 420 615 420 -o test.png. This will render the pixel at (615, 420). In the image I am sending below you can see that this pixel belongs to the black area. Note: you can use any pixel from the black area.
> 5.1. Examine if BSDFSampler::evaluate() and metalBRDF::evaluate() is called.
> 6. use  ./appleseed.cli <path_to_test_scene> -s 1 -t 1 -w 407 71 407 71 -o test2.png. This will render the pixel at (407, 71). In the image I am sending below you can see that this pixel belongs to the "normal" area. Note: you can use any pixel from the "normal" area.
> 6.1. Examine if BSDFSampler::evaluate() and metalBRDF::evaluate() is called.

* Currently no results.

### Tuesday
* GDB setup...
* Lars found out that:
> The materialsampler doesn't call the metalBRDF directly, but the BSDFWrapper::evaluate() (in src/appleseed/renderer/modeling/bsdf/bsdfwrapper.h:198). In that evaluate function, there is a cull check (line 213), which then prevents any further evaluation for the mentioned bad pixels.
  * This is very useful! Now the complete process is here.
* Examining bsdfwrapper::evaluate()
  * before `BSDFImpl::evaluate()` is called, the `is_culled()` is called.
  * `is_culled()` checks the `incoming` (direction calculated by sample() from outgoing) direction regarding to shading_basis.get_normal() - the perturbed normal! And here the `cos(n, incoming)` is lower than 0.0 - which clearly means that incoming light direction is below the geometric surface -- the thing I am trying to fix!
  * Rendering process updated: https://github.com/lorentzo/GSOC-Appleseed/wiki
* Future work:
  * microfacet modification of sample must be analysed. Because that function should produce the correct `incoming` direction.