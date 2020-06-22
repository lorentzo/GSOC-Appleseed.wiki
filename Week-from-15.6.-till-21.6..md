### Monday
* Further investigating why is `metalBRDF::evaluate()` not called for black pixels.
  * In theory that can be explained because of normal map. But currently the `evalute()` is not invoked at all.
  * Steps:
> 1. Position on master branch. By doing this I want to show that my modification is not the part of the problem.
> 2. Download the test scene and dependencies I am sending below. Put geometry in _geometry folder and normal map in sources folder Note: further steps can be also achieved with the existing test scenes available in my branch.
> 3. in renderer/kernel/lighting/materialsampler.cpp, BSDFSampler::evaluate() put checkpoint (also message using RENDERER_LOG_INFO("in BSDFSampler::evaluate()")) will do the job). This function is only calling m_bdsf.evaluate() -- in our case metalBRDF::evaluate() should be called.
> 4. in renderer/modeling/bsdf/metalBRDF.cpp, metalBRDF::evalute() put checkpoint (also message using RENDERER_LOG_INFO("in metalBRDF::evalute()")) will do the job).
> 5. use ./appleseed.cli <path_to_test_scene> -s 1 -t 1 -w 615 420 615 420 -o test.png. This will render the pixel at (615, 420). In the image I am sending below you can see that this pixel belongs to the black area. Note: you can use any pixel from the black area.
> 5.1. Examine if BSDFSampler::evaluate() and metalBRDF::evaluate() is called.
> 6. use  ./appleseed.cli <path_to_test_scene> -s 1 -t 1 -w 407 71 407 71 -o test2.png. This will render the pixel at (407, 71). In the image I am sending below you can see that this pixel belongs to the "normal" area. Note: you can use any pixel from the "normal" area.
> 6.1. Examine if BSDFSampler::evaluate() and metalBRDF::evaluate() is called.

* Currently no results.

### Tuesday
* GDB setup...
* Lars found out that:
> The materialsampler doesn't call the metalBRDF directly, but the BSDFWrapper::evaluate() (in src/appleseed/renderer/modeling/bsdf/bsdfwrapper.h:198). In that evaluate function, there is a cull check (line 213), which then prevents any further evaluation for the mentioned bad pixels.
  * This is very useful! Now the complete process is here.
* Examining bsdfwrapper::evaluate()
  * before `BSDFImpl::evaluate()` is called, the `is_culled()` is called.
  * `is_culled()` checks the `incoming` (direction calculated by sample() from outgoing) direction regarding to shading_basis.get_normal() - the perturbed normal! And here the `cos(n, incoming)` is lower than 0.0 - which clearly means that incoming light direction is below the geometric surface -- the thing I am trying to fix!
  * Rendering process updated: https://github.com/lorentzo/GSOC-Appleseed/wiki
* Future work:
  * microfacet modification of sample must be analysed. Because that function should produce the correct `incoming` direction.

### Wednesday & Thursday
* Found out that bsdfwrapper is called before metalBRDF. 
  * bsdfwrapper contains cosine multiplication and cull check. I have disbled cull check and modified cosine multipler.
* fixed the masking and probability of intersection function calculation. The problem was that I swapped the incoming and outgoing vectors. Outgoing (the view vector) is used in calculation of intersection probability (lambda) of perturbed or tangent facet. While incoming (light direction) is used for masking (G1) calculation.
* Also, I have fixed the masking in some cases (the provided implementation seems wrong, because it makes more sense and it differs from the paper). The problem was that in i->p->t->o cases, tangent direction should be used instead of perturbed normal.
* Also I have fixed the usage of incoming/outgoing throughout the code.
* I have disabled cull test and cos multiplier in bsdfwrapper. But I have used modified cos multiplier in my modification (also, I have used the shadow terminator, I will have a question about that tomorrow). My modification of cosine multiplier is different for i->p->t->o case.
* I have omitted the testing for perturbed normal validity for now (it seems it is not needed because I am performing calculations in world space).
* I have checked the vector directions (e.g. reflection calculation can cause problems). Everything seems fine
* For now the results are better, but still some artefacts are present. I will show it now.

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_18_6/106CBdef.png)

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_18_6/186back_culloff_cosmultoff_CB5.png)

### Friday
* Meeting with mentor. It seems that equation 23 might be wrong. It should be inspected.
* Questions for franz:
> 1. Physical surface shader is using lighting engine for color calculation. I am mostly working with path tracing light engine, I have seen there is also bidirectional path tracing lighting engine. Is this engine ready for usage? 
> **no, BDPT is not finished and not ready; don't bother with it at the moment**

> 2. local_geometry.m_shading_basis.to_parent(). I am bit confused by this to_parent() it should be a inverse to to_local(). That is, to_parent() is actually "to_world()", right? I am guessing that if I have only one object in the scene then the "parent" of that object is the world. But if I have world-obj1-obj2, then calling to_parent() on obj2 gives us obj1 space, right?
> **yes, absolutely, in appleseed's terminology: local = object, parent = world
> local/parent is just a generalization of object and world
> the reason why we need the more general local/parent terms is because appleseed supports the notion of "assemblies" (basically, sub-scenes), and moreover those can be nested arbitrarily
> but in many places, we just have local = object and parent = world
> note that even though assemblies can be nested, we compute a "flat" list of assemblies (assembly instances, really) at the beginning of rendering, so the hierarchy is always just object -> assembly instance -> world (i.e. there are always only three spaces, not arbitrarily many)**

> 3. In physicalsurfaceshader.h it is explained that OSL  can modfiy the shading basis.  But in basis modifer tests, bump texture is passed to the genericmaterial which is using BumpMappingModifier/NormalMappingModifier. Is this an older approach?
> **yes. There are two shading systems in appleseed: the built-in one (the original one), and the OSL one (which came later)
> both coexist nicely
> but it certainly makes things slightly confusing for newcomers
> generic_material is the material type for the built-in shading system
> osl_material is the material type for the OSL shading system
> BumpMappingModifier and NormalMappingModifier are exclusively used by the built-in shading system
> in general, you shouldn't bother with the built-in shading system, we don't plan to really extend it further; that said, all closures that are exposed to OSL are actually part of the built-in shading system (in other words, the same closures --BSDFs, EDFs, etc.-- are used in both shading systems)**

> 4. Despite the method for for basis modification, I assume the perturbed normal is obtained in local (texture) space. While working with BSDF, local_geometry.shading_point provides that perturbed normal in world space. Is this world space perturbed normal obtained by calling local_geometry.m_shading_basis.to_parent() on local perturbed normal? Where m_shading_basis is constructed around geometric normal?
> one important thing to remember is that in appleseed, generally speaking, shading happens in world space
> so intersection points, normals, tangents, incoming and outgoing directions, etc. are all expressed in world space when it comes to shading
> (more on that topic below)
> Where m_shading_basis is constructed around geometric normal?
> **the geometric normal is basically never used for shading because that would lead to facetting artifacts; the shading basis is constructed around the (original, unperturbed) shading normal; then the shading basis is optionally modified by the active shading basis modifier (which can be a bump modifier or a normal map modifier)
> all this happens in ShadingPoint::compute_shading_basis() in shadingpoint.cpp lines 770-861
> the important bits are:**

> `// Construct an orthonormal basis.`

> `const Vector3d& sn = get_original_shading_normal();`

> `const Vector3d bitangent = cross(tangent, sn);`

> `const double norm_bitangent = norm(bitangent);`

> `...`

> `const Vector3d t = bitangent / norm_bitangent;`

> `const Vector3d s = cross(sn, t);`

> `m_shading_basis.build(sn, s, t);`

> `...`

> `if (material_data.m_basis_modifier)`

> `{`

>     `m_shading_basis =`

>         `material_data.m_basis_modifier->modify(`

>             `*m_texture_cache,`

>             `m_shading_basis,`

>             `*this);`

> `}`

>  I assume the perturbed normal is obtained in local (texture) space
> **yes; if you want to see how the normal mapping basis modifier works, check normalmappingmodifier.cpp, it's a very short file
> here's the relevant code:**

> `// Lookup the normal map.`

> `Color3f normal_rgb;`

> `m_map->evaluate(texture_cache, SourceInputs(uv), normal_rgb);`

> `// Reconstruct the normal from the texel value.`

> `const double x = static_cast<double>(normal_rgb[0]);`

> `const double y = static_cast<double>(normal_rgb[m_y]);`

> `const double z = static_cast<double>(normal_rgb[3 - m_y]);`

> `const Vector3d normal(`

>     `x * 2.0 - 1.0,`

>     `y * 2.0 - 1.0,`

>     `z * 2.0 - 1.0);`

> `// Construct an orthonormal basis around the new normal.`

> `return Basis3d(`

>     `normalize(basis.transform_to_parent(normal)),`

>     `basis.get_tangent_u());`

> as you can see, we retrieve the (tangent space) normal, then transform it to world space using the (original, unperturbed) shading basis, which gives us a new (perturbed) shading basis that will be used for all subsequent shading

> 4. Just to check, for example in metalBRDF::sample() or metalBRDF::evaluate(), vectors incoming, outgoing, original_shading_normal and shading_normal are all in the same space, that is in world space?
> **correct, everything is in world space when it comes to shading; these conventions are all stated in src/appleseed/renderer/modeling/bsdf/bsdf.h:**

> `//`

> `// Conventions (Veach, 3.7.5, figure 3.3 on page 93):`

> `//`

> `//   * All direction vectors are expressed in world space.`

> `//`

> `//   * All direction vectors are unit-length and pointing outward.`

> `//`

> `//   * All probability densities are measured with respect to solid angle.`

> `//`

> `//   * When the adjoint flag is false, such as in path tracing, the BSDF`

> `//     characterizes the light flow.`

> `//`

> `//   * When the adjoint flag is true, such as in photon tracing, the BSDF`

> `//     characterizes the importance flow.`

> `//`

> `//   * Regardless of the adjoint flag, light and importance always flow`

> `//     from the incoming direction to the outgoing direction.`

> `//`

> `//   * The incoming direction is always the sampled direction.`

> `//`

> And I should be able to use those vectors in calculation without any transformation to different space?
> **it depends, you can, but sometimes the first thing a BSDF do in its sample() and evaluate() methods is to convert the incoming directions to tangent space, where the normal is always (0, 1, 0)
> that often makes sampling and evaluating BSDFs simpler
> for instance, the metal BRDF does exactly this in its evaluate() method (this code is actually in MicrofacetBRDFHelper which the metal BRDF uses):**

> `template <typename FresnelFun>`

> `static float evaluate(`

>     `const float                     alpha_x,`

>     `const float                     alpha_y,`

>     `FresnelFun                      f,`

>     `const BSDF::LocalGeometry&      local_geometry,`

>     `const foundation::Vector3f&     outgoing,`

>     `const foundation::Vector3f&     incoming,`

>     `Spectrum&                       value)`

> `{`

>     `foundation::Vector3f wo = local_geometry.m_shading_basis.transform_to_local(outgoing);`

>     `foundation::Vector3f wi = local_geometry.m_shading_basis.transform_to_local(incoming);`

>     `...`

> 5. Basis modifer tests (sandbox/tests/test scenes/basis modifiers) use only bump mapping. Is there a reason why normal maps were not used?
> **we just haven't added test scenes for normal mapping, but if you want to do that, it would be a welcome contribution!**
> As far as I know, bump mapping or normal mapping should give the same perturbed normal in the end, right? (assuming that heights in the bump map are corresponding to normals in normal map).
> **yes, i think so**


> 6. To define the material containing basis modification made by bump or normal map, only difference is keyword bump or normal in displacement_method, right?
> **that's correct
> the relevant code is in material.cpp lines 234-284, here are the relevant bits:

> `// Retrieve the displacement method.**`

`> const std::string displacement_method =`

`>     m_params.get_required<std::string>(`

`>         "displacement_method",`

`>         "bump",`

`>         make_vector("bump", "normal"),`

`>         context);`


`> // Create the basis modifier.`

`> if (displacement_method == "bump")`

`> {`

`>     const float offset = m_params.get_optional<float>("bump_offset", 0.5f);`

`>     const float amplitude = m_params.get_optional<float>("bump_amplitude", 1.0f);`

`>     return new BumpMappingModifier(displacement_source, offset, amplitude);`

`> }`

`> else`

`> {`

`>     const NormalMappingModifier::UpVector up_vector =`

`>         m_params.get_optional<std::string>("normal_map_up", "z", make_vector("y", "z"), context) == 
"y"`

`>             ? NormalMappingModifier::UpVectorY`

`>             : NormalMappingModifier::UpVectorZ;`

`>     return new NormalMappingModifier(displacement_source, up_vector);`

`> }`

> **keep in mind that this stuff is specific to the built-in shading system
> things work differently in OSL**

> 7. metalBRDF::sample(), metalBRDF::evaluate(), metalBRDF::evaluate_pdf() calculate everything in local space without taking in the account the attenuation factor, right? This factor is added in bsdfwrapper.h (cos_multiplier)?
> **your terminology is potentially confusing here: all these methods take world space arguments and return world space directions
> cos(incoming, normal) is sometimes called "weakening factor" which is less confusing than "attenuation factor"
> This factor is added in bsdfwrapper.h (cos_multiplier)?
> correct, the BSDF value is multiplied by the cosine factor if cosine_mult is true**

> 8. adjoint flag in bsdfwrapper.h is used only for photon mapping?
> **yes: more generally, it's set to true for adjoint methods, i.e. those for which rays carry importance rather than radiance
> SPPM is one of the method, light tracing (which is fully functioning but not exposed to the end user) is another**