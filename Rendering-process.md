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
  * `ShadingEngine::shade_environment()`

 `DiagnosticSurfaceShader::evaluate()` which is defined here: `renderer/modeling/surfaceshader/diagnosticsurfaceshader.cpp` (or `EnvironmentShader::evaluate()` in case of environment). I am not sure why is diagnostic used? Is it a default? Where is physical surface shader used in shading engine?
* Finally, `DiagnosticSurfaceShader::evaluate()` is calling OSL shader and/or BSDF::sample() to calculate sample value. 

QUESTIONS:

* I don't understand where is a lightning engine called? A physical surface shader is using lightning engine which is then using OSL shader and/or BSDF::sample() (e.g. bptlightning engine), but ShadingEngine::shade() is not using physical surface shader.
* Light engine or surface shader (if light engine is not used e.g. diagnosticsurfaceshader) is passing light geometry to the BSDF::sample()?

### Another approach
* [PhysicalSurfaceShader](https://github.com/appleseedhq/appleseed/blob/0c01e1e67e4e9460eed62bec1cf5b68841587ab9/src/appleseed/renderer/modeling/surfaceshader/physicalsurfaceshader.cpp) is evaluated when primary ray intersects an object. Q: Where is the code that invokes PhysicalSurfaceShader?
* For evaluation `SamplingContext`, `PixelContext`, `ShadingContext`, `ShadingPoint` are used.
  * `shading_context` contains light engine.
  * `shading_point` contains `shading_basis`. **NOTE:** OSL shaders can modify the shading basis in the shading point when using bump, normal maps or anisotropy.
* `PhysicalSurfaceShader::evaluation()` is using light engine for further value calculation in the intersected point. Example of light engine is [bidirection path tracing light engine](https://github.com/appleseedhq/appleseed/blob/3667a520a7f84edfaaebe20c4813aef67f8e1c42/src/appleseed/renderer/kernel/lighting/bdpt/bdptlightingengine.cpp). Important parameters: `SamplingContext`, `PixelContext`, `ShadingContext`, `ShadingPoint`
* `BDPTLightingEngine::compute_lighting()` is using `BDPTLightingEngine::connect()` which is calling `BSDF::evaluate()` with following parameters:
  * data: `camera_vertex.m_bsdf_data`
  * local_geometry: `local_geometry`
    * shading point
    * geometric normal
    * shading basis  **NOTE:** OSL shaders can modify the shading basis in the shading point when using bump, normal maps or anisotropy. -- which means that shading basis contains shading normal which is not equal to geometric normal if bump, normal maps or anisotropy are used.
  * outgoing: `static_cast<Vector3f>(normalize(light_vertex.m_position - camera_vertex.m_position))`
  * incoming: `static_cast<Vector3f>(camera_vertex.m_dir_to_prev_vertex)`
  * other
