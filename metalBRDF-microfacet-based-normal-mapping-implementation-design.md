### Acquire the perturbed normal.
**Supplemental implementation** in mitsuba is using texture sampling from a given normal map to obtain "the texture value at the intersection". Resulting normal is in local space.

**Appleseed** is using `local_geometry.get_shading_normal()` which contains "(possibly modified) world space shading normal at the intersection point".

NOTE: calculation must be made in local space!

### Validity of perturbed normal.
**Supplemental implementation** in mitsuba is using `Frame::cosTheta(v)` which "assuming that the given direction is in the local coordinate system, return the cosine of the angle between the normal and v". In this case `cosTheta(v) = v.z`.

In **Appleseed** I have defined `cosTheta(v)` same as above. Therefore, perturbed normal must be transformed to local space. To transform world space shading normal to local space, we can use: `local_geometry.m_shading_basis.transform_to_local(vector3f)` (similar as in `microfacethelper::evaluate()`)

### Geometry for shading
**Supplemental implementation** in mitsuba:
  * Constructs perturbed frame (aka Basis) using world space perturbed normal. As the perturbed normal is local, they use the original intersection Frame to transform perturbed normal to world space.
  * Then new intersection data for perturbed normal is set:
    * most of the intersection data is from the original input
    * shading and geometric frame are set to perturbed frame constructed above.

**Appleseed** already contains that in `local_geometry`.

### Shading incoming/outgoing vectors
**Supplemental implementation** in mitsuba:
* transform incoming to local using perturbed frame. Original input is in local space. First transform to world is performed using original frame. Then this world space input is tranformed to local space using perturbed frame.
* transform outgoing to local using perturbed frame. Similar as incoming.

**Appleseed** does that while evaluating the "nested" BRDF.

### i -> p -> o path evaluation
**Supplemental implementation** in mitsuba:
* Evaluate "nested" BRDF using perturbed intersection and perturbed local incoming/outgoing
* Add lambda_p contribution which is calculated using LOCAL perturbed normal and LOCAL incoming.
* Add G contribution which is calculated using LOCAL perturbed normal and LOCAL outgoing.

**Appleseed**:
* perturbed intersection data is contained in `local_geometry`. Perturbation of incoming/outgoing is done during evaluation of "nested" BRDF.
* lambda_p and G contribution are calculated as in supplement.

### i -> p -> t -> o path evaluation
**Supplemental implementation** in mitsuba:
* check if `dot(world outgoing, world tangent of perturbed normal) > 0`