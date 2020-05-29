The first step is to acquire the perturbed normal.
  * Supplemental implementation in mitsuba is using texture sampling from given normal map to obtain "the texture value at the intersection". Resulting normal is in local space.

Appleseed is using `local_geometry.get_shading_normal()` which contains "(possibly modified) world space shading normal at the intersection point".

NOTE: calculation must be made in local space!