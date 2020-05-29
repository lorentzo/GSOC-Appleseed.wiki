### Monday
* Testing modification on `metalBRDF` using [basis modifier test scenes](https://github.com/appleseedhq/appleseed/tree/master/sandbox/tests/test%20scenes/basis%20modifiers), [code](https://github.com/lorentzo/appleseed/blob/metalBRDF_mod_microfacet_normal/src/appleseed/renderer/modeling/bsdf/metalbrdf.cpp)
  * What is the difference between test 18 and test 19?
  * In test 18, normal/bump map is defined in as a part of a material ([imaterialfactory](https://github.com/appleseedhq/appleseed/blob/13eee9676c72c17c1c919d21413ae745fc6e5899/src/appleseed/renderer/modeling/material/imaterialfactory.cpp)). How is material connected to metalBRDF and as_metal.osl?
  * For now test images with microfacet based normal mapping are darker than ordinary normal mapping. Only sine texture seems different.
  * When I have used texture given from paper supplemental for testing normal mapping the warning occured: `2020-05-25T16:05:23.535996Z <013>    99 MB warning | 1 sample at pixel (508, 285) had NaN, negative or infinite components and was ignored.` (in both cases). What does it mean?
  * The code is still buggy I often get the above message.
* Final refining of [project plan](https://github.com/lorentzo/GSOC-Appleseed/wiki/Project-Plan).
  * I have used the new information over the bonding time to refine the project plan. 
  * The new project plan is more development orientated, but research is also present in every week.
* Further work:
  * Double-check the implementation for bugs and perform additional testing.
  * Make a project plan more visually pleasing.
  * Refine the contributions with specific deliverables in mind.
* First results images:
MBNM
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/first_results/MBNMmetalBRDF3215.png)
NM
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/first_results/metalBRDF3215.png)
* Other images are available [here](https://github.com/lorentzo/GSOC-Appleseed/tree/master/metalBRDF/first_results)

### Tuesday
* Further refning [project plan](https://github.com/lorentzo/GSOC-Appleseed/wiki/Project-Plan) and [deliverables](https://github.com/lorentzo/GSOC-Appleseed/wiki/Deliverables)
  * Now plan is more development orentated with specific deliverables.
* Testing and fixing `metalBRDF` modification ([code](https://github.com/lorentzo/appleseed/blob/metalBRDF_mod_microfacet_normal/src/appleseed/renderer/modeling/bsdf/metalbrdf.cpp)).
  * Problem are the spaces in which the calculation is made. 
  * Questions:
    * `local_geometry.m_shading_basis.to_parent()` what is parent?
    * why are some textures resulting in `2020-05-25T16:05:23.535996Z <013>    99 MB warning | 1 sample at pixel (508, 285) had NaN, negative or infinite components and was ignored.` even with appleseed implementations?

### Wednesday
* work on phd/EGEV2020

### Thursday
* Work on my phd/EGEV2020

### Friday
* work on my phd/EGEV2020
* fixing the metalBRDF modification
  * transfer vectors to local space except if appleseed BRDF is called with those vectors.
  * figure out when to use perturbed or original frame for transfering vectors to local space.
* Meeting with mentor
  * is multiple scattering an expected behavior if normal maps would be working correctly? (compare with displaced geometry)
  * how is tangent facet constructed? Using geometric or perturbed normal?
  * what is the meaning of `wt` in code?
  * in `local_geometry` the shading point contains all info required. Other variables in `local_geometry` are just a copy from shading point.
* Further work:
  * fix the vector calculations in metalBRDF calculation.
  * `wt`.
  * siggraph plan.