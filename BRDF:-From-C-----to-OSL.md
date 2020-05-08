## Introduction
Understand how is BRDF implemented using C++ integrated in OSL. Proposing steps with discussion with Franz and Est on discord. 

## Steps

### My conclusions with Franz's corrections.

For the sake of the example let's say I am implementing "prettyBRDF":

1. In `/renderer/modeling/bsdf` add and implement `prettyBRDF.h` and `prettyBRDF.cpp`. Where `prettyBRDF` is inheriting `BSDF`. Furthermore, `prettyBRDF` should implement at least `sample()`, `evaluate()` and `evaluate_pdf()`. Implement factory for `prettyBRDF`. 

2. Add `prettyBRDF.h` to `rendererrenderer/api/bsdf.h`.

3. Add prettyBRDF to project file updater: `renderer/modeling/project/projectfileupdater.cpp`. Franz: not needed, modifying the project updater is only required to migrate old scenes (e.g. that used prettyBRDF version 1) to new ones (to use pretyBRDF version 2).

4. Register `prettyBRDFFactory` in `renderer/modeling/bsdf/bsdffactoryregistrar.cpp`.

5. Register `prettyBRDF` as a closure in `renderer/kernel/shading/closures.cpp`.

6. Register `prettyBRDF` closure in `appleseed.shaders/as_osl_extensions.h.in`. Franz: this is needed if you want to be able to use prettyBRDF from OSL shaders, which is probably your case.

7. Define OSL interface `pretty.osl` for `prettyBRDF` in `appleseed.shaders/src/appleseed/` as using registered closure. Franz: it's not so much an "interface" as a "surface shader", but yes you can do that and that will allow to expose the closure as a node in e.g. Blender.

8. Add both `prettyBRDF.cpp/.h` and `pretty.osl` in `CMakeLists.txt` (`src/appleseed/CMakeLists.txt` and `src/appleseed.shaders/CMakeLists.txt respectively`).

NOTE: Franz: that's roughly the same workflow to add any new entity to the system

### Est suggestion

1. create a `BSDF`, like the existing ones.

2. register the factory only if you want to use it in the builtin shading system.

3. in `closures.h`, add one or more entries to the enum there with all the closures.

4. in `closures.cpp`, you need to add a new closure struct and a function to convert OSL params to `BSDF` InputValues.

NOTE: But better than duplicating the microfacet BRDFs, I think I'd personally try to modify the current ones, like glossy and metal. This way, current scenes work with your improvements and shader writing is easier.

NOTE: OSL closures can have optional parameters so you can in theory pass something to enable normal mapping