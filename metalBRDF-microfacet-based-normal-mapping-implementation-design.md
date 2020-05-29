### Acquire the perturbed normal.
**Supplemental implementation** in mitsuba is using texture sampling from a given normal map to obtain "the texture value at the intersection". Resulting normal is in local space.

**Appleseed** is using `local_geometry.get_shading_normal()` which contains "(possibly modified) world space shading normal at the intersection point".

NOTE: calculation must be made in local space!

### Validity of perturbed normal.
**Supplemental implementation** in mitsuba is using `Frame::cosTheta(v)` which "assuming that the given direction is in the local coordinate system, return the cosine of the angle between the normal and v". In this case `cosTheta(v) = v.z`.

In **Appleseed** I have defined `cosTheta(v)` same as above. Therefore, perturbed normal must be transformed to local space. To transform world space shading normal to local space, we can use: `local_geometry.m_shading_basis.transform_to_local(vector3f)` (similar as in `microfacethelper::evaluate()`)