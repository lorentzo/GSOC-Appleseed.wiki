This paper is fundamental for my project.

## Summary

## Keypoints per sections

### Abstract
* Normal mapping: using shading normals that deviate from geometric normals. Problems:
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