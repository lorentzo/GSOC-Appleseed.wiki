### Monday
* Fixing space where vector calculation is done.
  * Calculating G and lambda: all vectors should be in local space. If vector is in world space then transform it using basis created around original shading normal.
  * All vectors passed to nested BRDFs should be in world space.
  * All vectors returned from BRDFs are in world space.
* Fixing Vector3d to Vector3f casting. Franz, even better:
  * `const Vector3d v1(1.0, 2.0, 3.0);`
  * `const Vector3f v2(v1);`
  * `const Vector3f v3 = 2.0f * Vector3f(v1);`
* Running some test scenes. New artifact: probably view direction is used wrongly.