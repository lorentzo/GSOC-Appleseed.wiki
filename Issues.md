* Explore NaN values that occur using certain normal maps and metalBRDF.
* Try Furnance test (after implementing glossyBRDF)

### Implementation 
* microfacet_normal mapping flag in material? How to access it from bsdfwrapper?
* `sample()` function in mitsuba is bit unclear
* conversion of normal map RGB values to vectors: if channel has 128 it is not 0 but 0.0039.
* use keyword proposed by Est that enable/disable microfacet normal mapping for other BRDFs (not only metal, sheen and diffuse).
* problem of mirroring normal map in mitsuba compared to appleseed (e.g. simple6) -- "Sensors in Mitsuba areright-handed" -- mitsuba manual pg 135 -- "To switch the handedness, flip any one of the axes, e.g. by passing a scale transformation like <scale x="-1"/> to the sensor’s toWorld parameter."
* Consider the check: `if(dot(perturbed_normal_world, original_normal_world) <= 0 // cos theta`
   `|| std::abs(perturbed_normal_world.x) < 1e-6`
   `|| std::abs(perturbed_normal_world.y) < 1e-6)`. Lars proposed: `dot(pertubed_normal_world, geometric_normal_world) >= 1 - 1e-6) or`
`std::abs(pertubed_normal_local.y - geometric_normal_local) < 1e-6` -- also note "in local space, y is the principal direction" -- also "I'm totally in favor of calling the "regular pipeline" if the pertubed normal is (almost) equal to the geometric one. Anything else seems counterintuitive to me."

### Tests
* comparing mitsuba and applseed: why are light intensity and roughness so different?
* add normal mapping tests
* use more complex normal maps (not synthetic)


### General coding style
* Make the signatures of microfacet based modification functions as close as possible to existing functions.
  * If you're modifying a variable in a function, those variables are coming last.
* Remove unused white-spaces (spaces, indents, tabs, ...).
* Remove compiler warnings (e.g. unused variables).
* Remove repeating code.

