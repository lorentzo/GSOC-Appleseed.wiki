### One approach
Looking at:
* https://github.com/appleseedhq/appleseed/wiki/Renderer-Components
* https://github.com/appleseedhq/appleseed/wiki/Browsing-appleseed-Source-Code

I have concluded:
* Frame renderer delegates to tile renderer.
* Tile renderer delegates to pixel renderer.
* Pixel renderer delegates to sample renderer which is in `renderer/kernel/rendering/generic/genericsamplerenderer.cpp`.
* `GenericSampleRenderer::render_sample()` is called which is constructing primary ray and calculating intersection.
* Intersection of primary ray is shaded using `ShadingEngine::shade()` which shades both environment and objects (defined here: `renderer/kernel/shading/shadingengine.cpp`).
* `ShadingEngine::shade()`:
  * `ShadingEngine::shade_hit_point()`
    * OSL and surface shader are called here. Surface shader is `physical_surface_shader` as default.
  * `ShadingEngine::shade_environment()`
* [PhysicalSurfaceShader](https://github.com/appleseedhq/appleseed/blob/0c01e1e67e4e9460eed62bec1cf5b68841587ab9/src/appleseed/renderer/modeling/surfaceshader/physicalsurfaceshader.cpp) 
  * For evaluation `SamplingContext`, `PixelContext`, `ShadingContext`, `ShadingPoint` are used.
    * `shading_context` contains light engine.
    * `shading_point` contains `shading_basis`. **NOTE:** OSL shaders can modify the shading basis in the shading point when using bump, normal maps or anisotropy.
* `PhysicalSurfaceShader::evaluation()` is using light engine for further value calculation in the intersected point. Example of light engine is [bidirection path tracing light engine](https://github.com/appleseedhq/appleseed/blob/3667a520a7f84edfaaebe20c4813aef67f8e1c42/src/appleseed/renderer/kernel/lighting/bdpt/bdptlightingengine.cpp). Important parameters: `SamplingContext`, `PixelContext`, `ShadingContext`, `ShadingPoint`
* `BDPTLightingEngine::compute_lighting()`:
  * First, rays are traced from camera `BDPTLightingEngine::trace_camera()` and from light `BDPTLightingEngine::trace_light()`. These functions are using `path_tracer::trace()` which is using `BSDF::sample()` to calculate the incoming direction given the outgoing direction. Also OSL's `shading_context.execute_osl_shading` is performed here.
  * After that, `BDPTLightingEngine::connect()` is calling `BSDF::evaluate()` for results of `BDPTLightingEngine::trace_camera()` and `BDPTLightingEngine::trace_light()`. `BDPTLightingEngine::connect()` is calling `BSDF::evaluate()` with following parameters:
    * data: `camera_vertex.m_bsdf_data`
    * local_geometry: `local_geometry`
      * shading point
      * geometric normal
      * shading basis  **NOTE:** OSL shaders can modify the shading basis in the shading point when using bump, normal maps or anisotropy. (explained at physical_surface_shader.h) -- which means that shading basis contains shading normal which is not equal to geometric normal if bump, normal maps or anisotropy are used. How are [normal mapping modifier](https://github.com/appleseedhq/appleseed/blob/9c6daf3dc8667b57d824ff2f7967f046da317dd2/src/appleseed/renderer/modeling/material/normalmappingmodifier.cpp) and [bumpmappingmodifier](https://github.com/appleseedhq/appleseed/blob/ed7d9f13361d0bddd292b492cf833d12da6561df/src/appleseed/renderer/modeling/material/bumpmappingmodifier.cpp) connected to that?
    * outgoing: `static_cast<Vector3f>(normalize(light_vertex.m_position - camera_vertex.m_position))`
    * incoming: `static_cast<Vector3f>(camera_vertex.m_dir_to_prev_vertex)`
    * other
* Other example of lighting engine is [path tracing lighting engine](https://github.com/appleseedhq/appleseed/blob/d68bf9a772fa3816bb43c590dfd5dc65dedbd9a5/src/appleseed/renderer/kernel/lighting/pt/ptlightingengine.cpp).
  * First `physical_surface_shader` calls `ptlightingengine::compute_lighting()` which invokes `do_compute_lighting()` which calls `PathTracer::trace()`. ptlightingengine.cpp also provides `PathVisitor` which is called during `PathTracer::trace()`
  * `PathTracer::trace()` first collects BSSRDF, BSDF and EDF. Then `PathTracer::process_bounce()` is called which:
    * calls `m_path_visitor.on_scatter(vertex)` which calls `add_direct_lighting_contribution_bsdf()` which calls `integrator.compute_outgoing_radiance_light_sampling_low_variance()` (DirectLightingintegrator) which calls `add_non_physical_light_sample_contribution()` which calls `m_material_sampler.evaluate()` and finally in `materialsamplers.cpp`, `BSDFSampler::evaluate()` is calling BSDFWrapper::evaluate() which is calling `m_bsdf.evaluate()`
    * calls `m_bsdf->sample()`