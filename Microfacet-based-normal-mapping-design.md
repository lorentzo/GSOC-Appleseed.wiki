Microfacet based normal mapping introduces a change of paradigm where normal from normal map is used to perturb the microfacet normal rather than shading normal.

### User perspecive
From the user perspective, microfacet based normal mapping is a wrapper over:
* normal map (or derivations),
* arbitrary BRDF.

In an OSL nodding environment microfacet based normal mapping model would accept at least normal map and BRDF as input.

### Developer perspective
