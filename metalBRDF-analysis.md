## Implementation

[metalBRDF](https://github.com/appleseedhq/appleseed/blob/890575a566c975a3bf21b884c9bdadf18e392196/src/appleseed/renderer/modeling/bsdf/metalbrdf.cpp) is inheriting BSDF, therefore needs to implement the following functions:
* `sample()`
  * Description: Given an outgoing direction, sample the BSDF and compute the incoming direction, its probability density and the value of the BSDF for this pair of directions. Return the scattering mode. The returned scattering mode can only be None, Diffuse, Glossy or Specular. If the scattering mode is None, the BSDF value is undefined. If the scattering mode is any other value than None, the returned PDF value must either be equal to DiracDelta or must be strictly positive.
  * Called by [diagnosticsurfaceshader](https://github.com/appleseedhq/appleseed/blob/890575a566c975a3bf21b884c9bdadf18e392196/src/appleseed/renderer/modeling/surfaceshader/diagnosticsurfaceshader.cpp) and [path tracer](https://github.com/appleseedhq/appleseed/blob/890575a566c975a3bf21b884c9bdadf18e392196/src/appleseed/renderer/kernel/lighting/pathtracer.h)
* `evaluate()`
  * Description: Evaluate the BSDF for a given pair of directions. Return the PDF value for this pair of directions. If the returned probability is zero, the BSDF value is undefined.
  * Called by [bdptlightingengine](https://github.com/appleseedhq/appleseed/blob/3667a520a7f84edfaaebe20c4813aef67f8e1c42/src/appleseed/renderer/kernel/lighting/bdpt/bdptlightingengine.cpp) and [lighttracer](https://github.com/appleseedhq/appleseed/blob/d68bf9a772fa3816bb43c590dfd5dc65dedbd9a5/src/appleseed/renderer/kernel/lighting/lighttracing/lighttracingsamplegenerator.cpp)
* `evaluate_pdf()`
  * Evaluate the PDF for a given pair of directions.
  * called by [bdptlightingengine](https://github.com/appleseedhq/appleseed/blob/3667a520a7f84edfaaebe20c4813aef67f8e1c42/src/appleseed/renderer/kernel/lighting/bdpt/bdptlightingengine.cpp)

### General parameters
* `data`: normal_reflectance, edge_tint, edge_tint_weight, reflectance_multiplier, roughness, anisotropy, energy_compensation
  * These values are registered for closure inputs.
* `local_geometry`: defined in `BSDF::LocalGeometry`. Consists of:
  * `m_shading_point` ([ShadingPoint](https://github.com/appleseedhq/appleseed/blob/8c32045818c11a1ac6c9d0305f39a90e03b45066/src/appleseed/renderer/kernel/shading/shadingpoint.h)). Interesting functions:
    * `get_original_shading_normal()` -- original world space shading normal at the intersection point
    * `get_shading_normal()` -- (possibly modified) world space shading normal at the intersection point
    * `get_geometric_normal()`  -- world space geometric normal at the intersection point
    * `get_shading_basis()` --  world space orthonormal basis around the (possibly modified) shading normal
    * `get_dpdx()`, `get_dpdy()` --  return the screen space partial derivatives of the intersection point (tangents?)
    * other: `get_point()`
  * `m_geometric_normal` (`Vector3f`): world space geometric normal at the shading point, unit-length
  * `m_shading_basis` ([Basis3f](https://github.com/appleseedhq/appleseed/blob/96c4992476ed9a5c5d49e64ce21259cb09c1cacd/src/appleseed/foundation/math/basis.h)): world space shading basis at the shading point
    * `get_normal()` -- basis vector #1
    * `get_tangent_u()` -- basis vector #2
    * `get_tangent_v()` -- basis vector #2
    * `transform_to_local()`
    * `transform_to_parent()`
* `modes`: defined in `renderer/kernel/lighting/scatteringmode.h`
  * `has_diffuse()`, `has_glossy()`, `has_specular()`, ...

### metalBRDF::sample()
* If `roughness == 0` and has specular mode use `SpecularBRDFHelper::sample()` (`renderer/modeling/bsdf/specularhelper.h`). Return this value.
* If has glossy mode use `MicrofacetBRDFHelper::sample()` (`renderer/modeling/bsdf/microfacethelper.h`). Return this value.

#### Specific input parameters:
* `sampling_context` (`SamplingContext`)
  * SamplingContext is [global type](https://github.com/appleseedhq/appleseed/blob/c353bb4da2772d53c8d7443b1b9a58bb2d2ebeaf/src/appleseed/renderer/global/globaltypes.h) of [QMCSamplingContext](https://github.com/appleseedhq/appleseed/blob/d68bf9a772fa3816bb43c590dfd5dc65dedbd9a5/src/appleseed/foundation/math/sampling/qmcsamplingcontext.h)
* `outgoing` (`Dual3f`): world space outgoing direction, unit-length, pointing outward.

#### Returns
* `sample` ([BSDFSample](https://github.com/appleseedhq/appleseed/blob/890575a566c975a3bf21b884c9bdadf18e392196/src/appleseed/renderer/modeling/bsdf/bsdfsample.h))
  * `incoming` (`Dual3f`) - world space incoming direction, unit-length, defined only if m_mode != None
  * `value` ([DirectShadingComponents](https://github.com/appleseedhq/appleseed/blob/890575a566c975a3bf21b884c9bdadf18e392196/src/appleseed/renderer/kernel/shading/directshadingcomponents.h)) - BSDF value, defined only if m_mode != None
    * `diffuse`, `glossy`, `volume`, `emission`, `beauty` ([Spectrum](https://github.com/appleseedhq/appleseed/blob/8c32045818c11a1ac6c9d0305f39a90e03b45066/src/appleseed/renderer/utility/rgbspectrum.h))
  * `probability` (`float`) - PDF value
  * `mode` (`ScatteringMode::Mode`) - scattering mode
  * other: aov_components, min_roughness

### metalBRDF::evaluate()
* If has glossy mode use `MicrofacetBRDFHelper::evalute()` (renderer/modeling/bsdf/microfacethelper.h). Return this value.

#### Specific input parameters:
* `outgoint` (`Vector3f`) world space outgoing direction, unit-length, pointing outward.
* `incoming` (`Vector3f`) world space incoming direction, unit-length, pointing outward.

#### Returns:
* `value` (`DirectShadingComponents`)
* `pdf` (`float`)

### metalBRDF::evaluate_pdf()
* If has glossy mode use `MicrofacetBRDFHelper::pdf()` (`renderer/modeling/bsdf/microfacethelper.h`). Return this value.

#### Specific input parameters:
* `outgoint` (`Vector3f`) world space outgoing direction, unit-length, pointing outward.
* `incoming` (`Vector3f`) world space incoming direction, unit-length, pointing outward.

#### Returns
* `pdf` (`float`)

## OSL closure
* Registered as closure [renderer/kernel/shading/closures.cpp](https://github.com/appleseedhq/appleseed/blob/f8cc01671f9e393a4087e66e144f3c15334c8fbc/src/appleseed/renderer/kernel/shading/closures.cpp#L866) and [appleseed.shaders/as_osl_extensions.h.in](https://github.com/appleseedhq/appleseed/blob/f8cc01671f9e393a4087e66e144f3c15334c8fbc/src/appleseed.shaders/as_osl_extensions.h.in#L80)
  * normal, tangent, normal_reflectance, edge_tint, edge_tint_weight, reflectance_multiplier, roughness, anisotropy, energy_compensation
* OSL surface shader defined in[appleseed.shaders/src/appleseed](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed.shaders/src/appleseed/as_metal.osl), manual [maya docs](https://appleseed.readthedocs.io/projects/appleseed-maya/en/master/shaders/material/as_metal.html#label-as-metal)