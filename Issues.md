* Explore NaN values that occur using certain normal maps and metalBRDF.
* Try Furnance test (after implementing glossyBRDF)

### Code
* Remove `use_microfacet_normal_mapping` variable that determines if the microfacet based normal mapping should be used, and use keyword proposed by Est.
* Make the signatures of microfacet based modification functions as close as possible to existing functions.
  * If you're modifying a variable in a function, those variables are coming last.
* Remove unused white-spaces (spaces, indents, tabs, ...).
* Remove compiler warnings (e.g. unused variables).
* Consider the check: `if(dot(perturbed_normal_world, original_normal_world) <= 0 // cos theta`
   `|| std::abs(perturbed_normal_world.x) < 1e-6`
   `|| std::abs(perturbed_normal_world.y) < 1e-6)`. Lars proposed: `dot(pertubed_normal_world, geometric_normal_world) >= 1 - 1e-6) or`
`std::abs(pertubed_normal_local.y - geometric_normal_local) < 1e-6` -- also note "in local space, y is the principal direction" -- also "I'm totally in favor of calling the "regular pipeline" if the pertubed normal is (almost) equal to the geometric one. Anything else seems counterintuitive to me."
* Remove repeating code.
* Create `microfacetbasednormalmappinghelper.cpp`
* Investigate `pdot` vs `dot`.
  * If `dot` is used in Heaviside, then change the code.
