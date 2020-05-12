### Literature
* https://github.com/appleseedhq/appleseed/wiki/Renderer-Components
* https://github.com/appleseedhq/appleseed/wiki/Browsing-appleseed-Source-Code

### Steps:
* Frame renderer delegates to tile renderer.
* Tile renderer delegates to pixel renderer.
* Pixel renderer delegates to sample renderer which is in renderer/kernel/rendering/generic/genericsamplerenderer.cpp.
* GenericSampleRenderer::render_sample() is called which is constructing primary ray and calculating intersection.
* Intersection of primary ray is shaded using ShadingEngine::shade() which shades both environment and objects (defined here: renderer/kernel/shading/shadingengine.cpp).
* ShadingEngine::shade() is using DiagnosticSurfaceShader::evaluate() which is defined here: renderer/modeling/surfaceshader/diagnosticsurfaceshader.cpp (or EnvironmentShader::evaluate() in case of environment). I am not sure why is diagnostic used? Is it a default? Where is physical surface shader used in shading engine?
* Finally, DiagnosticSurfaceShader::evaluate() is calling OSL shader and/or BSDF::sample() to calculate sample value. 

QUESTIONS:

* I don't understand where is lightning engine called? Physical surface shader is using lightning engine which is then using OSL shader and/or BSDF::sample() (e.g. bptlightning engine), but ShadingEngine::shade() is not using physical surface shader.
* Light engine or surface shader (if light engine is not used e.g. diagnosticsurfaceshader) is passing light geometry to the BSDF::sample()?

