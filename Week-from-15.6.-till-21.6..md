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

### Wednesday & Thursday
* Found out that bsdfwrapper is called before metalBRDF. 
  * bsdfwrapper contains cosine multiplication and cull check. I have disbled cull check and modified cosine multipler.
* fixed the masking and probability of intersection function calculation. The problem was that I swapped the incoming and outgoing vectors. Outgoing (the view vector) is used in calculation of intersection probability (lambda) of perturbed or tangent facet. While incoming (light direction) is used for masking (G1) calculation.
* Also, I have fixed the masking in some cases (the provided implementation seems wrong, because it makes more sense and it differs from the paper). The problem was that in i->p->t->o cases, tangent direction should be used instead of perturbed normal.
* Also I have fixed the usage of incoming/outgoing throughout the code.
* I have disabled cull test and cos multiplier in bsdfwrapper. But I have used modified cos multiplier in my modification (also, I have used the shadow terminator, I will have a question about that tomorrow). My modification of cosine multiplier is different for i->p->t->o case.
* I have omitted the testing for perturbed normal validity for now (it seems it is not needed because I am performing calculations in world space).
* I have checked the vector directions (e.g. reflection calculation can cause problems). Everything seems fine
* For now the results are better, but still some artefacts are present. I will show it now.

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_18_6/106CBdef.png)

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_18_6/186back_culloff_cosmultoff_CB5.png)
