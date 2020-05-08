This paper is fundamental for my project.

Paper and supplemental are available [here](https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/)

## Summary
Satisfy energy conservation and symmetry problem by reformulating normal mapping from perturbing shading normal to perturbing microfacet normal.

Using only two facets per shading in microsurface profile enables hi-frequency detail preservation which is important because the appearance is dominated by facet that is defined by normal from normal map and user-specified BRDF.

Perturbing microfacet normal rather than shading normal fixes the problem of non-symmetry.

Energy conservation is fulfilled using multiple scattering. Depending on tangent facet BRDF various implementations of multiple scattering exist:
* If tangent facet has user-specified BRDF (that is same as facet with perturbed normal) then the random walk is used which allows infinite order scattering. But the random walk is slow and it isn't working with every light transport algorithm. Further, it should importance and multiple importance sampling is desirable for lowering the variance.
* If tangent facet has purely specular BRDF, 2nd order scattering is possible with the analytical model which works with any light transport algorithm.

The resulting model is a wrapper over arbitrary BRDF and a normal map.

## Keypoints per sections

### Abstract
* Normal mapping: shading of the surface using shading normals that deviate from geometric normals. Problems:
  * Monte Carlo path tracing: 
    * asymmetry,
    * back-facing normals,
    * energy loss,
    * appearance: black fringes,
    * light transport: different results for forward and backward tracing.
* Proposed solution: microfacet-based normal mapping. It requires the same input as classic normal mapping and works with arbitrary BRDF.
  * Idea: construct microfacet surface made of two facets per shading point:
    * one given by normal map at shading point,
    * additional facet that ensures that average microsurface normal equals the geometric normal.
  * Resulting microfacet BRDF does not replicate the appearance of classic normal mapping, but it is well defined:
    * symmetric,
    * energy conserving,
    * same results for forward, backward and bidirectional path tracing.

### Introduction
Geometric details:
* Normal mapping techniques. Started with [Blinn 1978]. 
* Parallax mapping techniques. Not mentioned in the paper, mentioning here because of completeness (good overview: Real-time rendering, ch6: Texturing, ch17: Curves and Curved Surfaces).
* Displacement mapping techniques. The most realistic but the most expensive. Usually, replaced by normal and parallax mapping techniques.

Problem with normal mapping:
* Physically based rendering is obtained by deriving a model of light transport within the appropriate framework [Veach 1977]. Consistency of framework, important for Monte Carlo path tracing, is violated by normal mapping:
  * symmetry,
  * energy conservation.
* Part of the problem is solved by [Veach 1977], but visible artifacts are still present. One solution is to use displacement mapping where geometry is not faked. 

Proposed solution:
* Use normal mapping for faking geometric details over a flat surface by using microfacet model as a replacement for a shading normal. This alternative definition of normal mapping:
  * is symmetric: works with bidirectional techniques,
  * is energy-conserving: no energy loss, therefore, no visual artifacts such as black fringes but lower contrast is present,
  * causes "no problems" for Monte Carlo path tracing,
  * depends on the user input: normal map and BRDF,
  * "default model" (see equation 23) has an analytic expression,
  * "general model" (see algorithm 1) is evaluated stochastically it has no analytic sampling PDF (Metropolis light transport requires additional modifications)

### Related work
* Microsurface profile (tangent and normal facet) is a variant of V-cavity model [Torrance and Sparrow 1967].
* Microfacet model construction by [Heitz 2014]
* Evaluation of multiple scattering BRDF using random walk [Heitz 2016]. NOTE: Est mentioned that a random walk is not a good way to evaluate multiple scattering BRDF.
* Level of detail. For short distances, the normal map is used to perturb shading normal. For large distances normal map data is merged into BRDF roughness value [Han et al 2007], [Toksvig 2005], [Dupuy et al. 2013], [Olano and Baker 2010].

### Analysis of normal mapping problems.
Non-symmetry:
* Perturbed shading normals correspond to non-symmetric BRDF modification causing the problem with bidirectional light transport.
  * To achieve the effect of perturbed shading normal, foreshortening factor for light vector must use shading normal instead of geometric normal which results in non-symmetrical BRDF. [FURTHER DISCUSSION REQUIRED].

Tilting of the positive hemisphere:
* Shading normals that represent fake geometry tilt positive hemisphere of outgoing directions so that the part of the hemisphere is under the real surface causing:
  * contributions from the negative part of the hemisphere (view direction below the hemisphere) must be discarded which results in black fringes and darkening,
  * leaking light through the surface where positive part of the hemisphere is under the surface.

Energy conservation:
* Foreshortening factor can be moved outside of the integral equation for energy conservation. Viewing directions perpendicular to geometric normal can cause large values.

### Microsurface model
Microfacet model as an alternative to shading normals. Instead of replacing geometric normal with sampled normal from the normal map, use the sampled normal to determine the orientation of microfacets. 
* Apparent orientation of the surface is changed locally, maintaining BRDF validity using microfacet theory.

#### 1. Microsurface profile
Microsurface is composed of asymmetric cavities inspired by V-cavity model [Torrance and Sparrow 1967] composed of only two facets [INVESTIGATE MORE]:
* one facet is orientated by sampled normal from the normal map (aka perturbed normal) this normal has the dominant influence on the appearance,
* the other is tangent to the geometric surface. This facet ensures that the average normal of microsurface remains the geometric normal. Where the average normal of the microsurface is normal of both facets weighted by their areas).

Key points:
* This definition results in the discrete distribution of microfacet normals (Dirac delta distributions) which enables preserving high-frequency detail. That is, the final appearance of the surface is the result of microsurface and BRDF.
* This configuration maximizes the surface area with perturbed normal and minimizes surface area with tangent normal. That is why the perturbed normal is dominant in appearance.
* Tangent facet is not interacting with half of the incident directions.

#### 2. Distribution of normals.
Distribution of normals describes the area of microfacets which normals are pointing in a certain direction. The area is scaled on the unit surface (equation 4). [INVESTIGATE MORE]

#### 3. Projected areas and intersection probabilities.
* Projected areas of both facets (equations 6 and 7).
* Probability that ray from view direction intersects one or the other facet depends on facet area (equations 8 and 9).
* Distribution of visible normals depends on intersection probability (equation 10). [INVESTIGATE MORE]

#### 4. Masking function
Determines a fraction of microfacets with certain normal visible from view direction. In this case:
  * both facets are fully visible and masking function equals to 1,
  * one of them is back facing (the projected area is 0) and other one is partially masked.

equation 13. [INVESTIGATE MORE]

#### 5. Masking-shadowing function
Constructed using masking function with the assumption of no correlation between masking and shadowing. Equation 14. [INVESTIGATE MORE]

### BRDF of the microsurface
Derive BRDF of microsurface which is a wrapper over:
* input BRDF that defines facet BRDF,
* normal map (or derivative) that defines facet orientation.

#### 1. Single scattering BRDF
* Contribution of facets with a single microfacet normal and microfacet BRDF to the BRDF for the entire surface can be obtained from single scattering microfacet BRDF [Heitz 2014] (equation 15).
  * In our case BRDF expression is simplified (equation 17) which is the sum of [INVESTIGATE MORE]:
    * cosine weighted microfacet BRDF of facet with perturbed normal multiplied by intersection probability and shadowing function.
    * cosine weighted microfacet BRDF of facet with tangent normal multiplied by intersection probability and shadowing function.

#### 2. Multiple-scattering BRDF
* Multiple scattering BRDF of a microsurface can be defined as the expectation of random-walk on the microsurface [Heitz 2016]. Algorithm 1.
* NOTE: Approach with the random walk is not preferred for Appleseed (Est). 
* NOTE: If tangent facet BRDF is specular (with 1st or 2nd order scattering) model is analytical and random walk is not required. See more in the next section and equation 23. I propose implementing this case. [INVESTIGATE MORE]

### Choosing BRDF for tangent facet
BRDF of facet with perturbed normal is given by the user. BRDF of tangent facet has more options but it should interfere as little as possible with the average material appearance. Options:
* BRDF of the tangent facet is the same as BRDF of perturbed facet.
  * It will contribute similarly as surrounding perturbed facets would. 
  * Evaluation and sampling: requires a random walk approach (algorithm 1)
    * Special case if tangent facet BRDF is diffuse (Lambertian). Multiple scattering, in this case, doesn't require a random walk algorithm and it can be computed analytically using the radiosity method [Goral et al 1984]. Still, random walk is required for importance sampling.
* Using purely specular BRDF (equation 22) for BRDF of the tangent facet.
  * Tangent facet is a reflector of the perturbed facet and the resulting appearance of the microsurface is driven by perturbed facet and its BRDF.
  * Note that sampling can't be performed for this case, therefore random walk should be modified. Modification is given in Algorithm 2. Where random walk is still used.
  * Analytic single and double scattering (1st and 2nd order scattering). Figure 10 and discussion expose that 1st and 2nd order scattering with specular BRDF for tangent facet give analytic expression (not random walk needed!). Equation 23. [INVESTIGATE MORE].

### Results
The model is implemented in Mitsuba renderer. [Here](https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/) is the source code. [INVESTIGATE MORE]

#### Validation
* Artefacts:
  * PROBLEM: classical normal mapping produces black areas where specular reflection is oriented towards the surface. Also, present on the height-mapped surface if path tracer is cut after the first bounce (but it disappears if all bounces are calculated).
  * SOLUTION: Proposed multiple scattering component of microfacet based normal mapping produce appearance without black regions (similar to full path-traced simulation).
  * NOTE: microscopic multiple scattering component does not match macroscopic multiple scattering that occurs on the displaced surface. These are fundamentally different scales and effects. The microscopic multiple scattering component is required to remove artifacts such as black regions.
 
* Energy conservation
  * White furnace test for energy conservation.
  * Multiple scattering component loses less energy compared to classic normal mapping and passes the white furnace test only if all scattering orders are calculated. Limiting the scattering order results in energy loss.

* Symmetry
  * PROBLEM: Classical normal mapping is resulting in non-symmetric BRDF which causes different results for forward, backward path tracing and Metropolis light transport. [Veach 1996] proposed a factor that fixes this but results in unaccepted variance. As classic normal mapping is not converging to the same result it can not be used for bidirectional path tracing.
  * SOLUTION: proposed micro-facet based normal mapping is symmetric and works consistently with any light transport algorithm (additional modifications for metropolis light transport is required)

* Performance
  * The Proposed model is more costly than classic normal mapping. Larger cost is visible if the geometry is simple. For complex geometry, the cost of the proposed model is becoming closer to classic normal mapping.

#### Choosing the best model
* Using the same BRDF for the tangent facet as for facet with perturbed normal produce more saturated appearance than using specular BRDF for the tangent facet. Explanation: absorption factor (Fresnel for microfacet BRDFs and albedo for diffuse BRDF) is multiplied twice as often during the random walk if tangent facet has the same BRDF as facet with perturbed normal. NOTE: this model is implemented as "general model"
* Energy loss (because of limited scattering order) produces a more contrasting appearance.
* BEST MODEL: Using specular BRDF for tangent facet produces the best result. This model can be evaluated analytically (faster than random walk and without additional variance). Equation 23. Implementation name: normalmap_microfacet_default. NOTE: we don't need a random walk. This model is implemented as a "default model"[INVESTIGATE MORE]

#### Implementation in a path tracer
* Integration: microfacet-based normal mapping is the wrapper over the input BRDF and normal-map texture. It is compatible with any BRDF model (parametric, measured, etc.) and any normal map or equivalent (bump, derivative, etc). NOTE: I think that wrapper is the way it should be implemented in the Appleseed. [INVESTIGATE MORE]
* Best model: the model with specular BRDF for the tangent facet. It is analytical, works with any light transport. Given in Equation 23. Implementation in normalmap_microfacet_default. [INVESTIGATE MORE]
* General model: stochastic evaluation (not closed-form PDF), random walk, algorithm 1, implementation normalmap_microfacet. Use random walk for importance sampling. Unbiased stochastic estimate and unbiased importance sampling enable multiple importance sampling. Requires modification for MLT. NOTE: if we decide on this, we should replace random walk with something else.

### Conclusion
* Reformulate normal mapping based on microfacet theory. Replacement for classical normal mapping. 
* Developed model is energy conserving and symmetrical.
* Proposed normal mapping does not solve the problem with energy loss when interpolating vertex normals. 
