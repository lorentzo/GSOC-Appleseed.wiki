### Monday & Tuesday
* Checking the equation 23 and its implementation both in mine and mitsuba code. 
* It seems everything is correct.
  * i -> p -> o: view and light direction intersect perturbed normal. Therefore, metalBRDF is evaluated for original view and light directions. Also, perturbed facet is checked for masking and intersection.
  * i -> p -> t -> o: check how much light is arriving at tangent facet, check how much of it is reflected at a perturbed face, check the intersection probability with perturbed facet. Evaluate metalBRDF using original view and reflected light direction.
  * i -> t -> p ->o: similar as above but different direction.
* note the two bullets at pg 7, paragraph 1 (Evaluation and sampling). Here is 1-G1(w'o, wp) explained.
* note the equation 13. Despite the masking is defined as fraction of microfacets with normal wm visible from wi, the eq13 is independent of input wm (which can be wp or wt). It actually takes the wp and wt in the consideration at the same time. Which is strange at first and this also brought us to wrong conclusions. For understanding equation 13 and masking which is specific for our case look at the figure 6 and its description.
* meeting with mentor:
  * add check for wi, wo validity
  * add regular dot product and heaviside
  * move modification to a file.
* moving a modification to a file
  * both .cpp and .h separation. Header should be used for definition if templates or inlines are used
  * for now I think that modification should be on bsdfwrapper level. 

### Wednesday
* Separating the modification in a file. 
* Modification is invoked in bsdfwrapper.h

### Thursday
* Finishing microfacet normal mapping moving to microfacetnormalmappinghelper.h
* Using heaviside in masking.
* Further work:
  * light tracing option in .appleseed file.
  * check lambda and G. Check sample().
  * dark regions are too dark: roughness? Environment? Try one pixel sample test.

### Friday
* testing roughness. Rougness doesn't change dark areas for normal mapping
* testing environment. Environment doesn't change dark areas for normal mapping
* testing bumps made using real geometry. 
  * if only point light is used, then shadows are dark and depend on point light position.
  * **if environment is used, shadows are not so dark!**
* Also, it seems that evaluate() is called for direct light contribution BSDF value calculation and sample() is used for global, hemisphere sampling, contribution -- that is, sample() should take in the account the environment!
* it seems that my modification of sample() is wrong.
* Further work:
  * sample() modification.