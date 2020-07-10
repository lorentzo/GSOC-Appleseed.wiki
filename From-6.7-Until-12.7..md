### Monday
* masking function in sample() causes the dark areas.
* evaluate() for dark areas always gives 0. Therefore, sample() is important for solving that.

### Tuesday
* I have completely rewritten the sample() function. So it has a form without any simplifications similar to equation 23.
* I have refactored evaluate() and evaluate_pdf() so that is not using additinal checks which should enhance the peformance.
* I have made this to make sure that additional code is not introducing some wrong values.
* Good side is those dark areas are not existing anymore. But unfortunately, this resulted in a much darker image. That led me to investigate if the usage of outgoing and incoming directions is correct. 
* I got interested again by what actually wi and wo represents in the paper. This is important because the intersection probability function and masking function depend on those. On first it seems that wi is outgoing and wo outgoing, but later I think that authors are not consistent with notation, similar as there was confusion with ordinary and clamped dot. I will ask the authors about this.

### Wednesday
* I have found out that in places where perturbed normal should be equal to original normal is actually bit perturbed. And this small perturbation should be ignored. That is, original normal should be used. Also, in cases where original normal is used or perturbed normal is very close to the original normal, the modification can not be used because tangent vector is undefined. So I have "turned off" the modification for those cases. You will see the bright result in areas where normal map is not used.
* I have figured out that I was assiging the pdf in a wrong way to a sample after the calculation and modification of pdf. So I have fixed that.
* I have contacted the authors about the wi and wo: 
> In Section 3.1. wo represents light (or incoming) direction. wi
 > represents eye (or outgoing) direction. That is also visible in Figure
 > 2. But then later, in Section 6.2. and Equation 23, I am not sure if wi
 > and wo still represent light and eye direction. Can you please clarify
 > what exactly wi and wo represent in Section 6.2. and Equation 23?

In general, by "incoming" (wi) and "outgoing" (wo) we mean the direction
in which the path was traced. wi always points to the previous vertex
and wo to the next vertex on the path. So whether wi or wo go in the
direction of light or eye dependes on the path direction: eye -> light
(path tracing) or light -> eye (light tracing). Since f2 is symmetric,
Equation 23 can be used in both cases in that way.
In Section 3.1 we fix this notation to the view of standard path tracing
to better demonstrate the non-symmetry. In this case, the previous
vertex is on the eye subpath and the next vertex on the light subpath:
wi goes to the eye and wo to the light.

 > Also, in the path notation i -> p -> o. Can you please clarify exactly
 > what i and o stand for? I assumed so far that i stands for light or
 > incoming direction, while o stands for view that is, outgoing direction.

This notation is consistent with our definition of incoming and outgoing
as explained above, i.e. "i" refers to incoming (previous) vertex and
"o" to the outgoing (next) vertex as traced.

* so if I understand correctly, outgoing in appleseed is wo and incoming in appleseed is wi. I have used this notation to fix my code.

### Thursday
* Refactoring code.
* for cases where geometric normal is similar to perturbed normal added dot(geometric normal, perturbed normal) > 1.0f-1e6 check. In this case modification is not called.
* Very nice results:

Original, only environment light:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_7/original_onlyenv.png)

Modification, only environment light:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_7/modification_onlyenv.png)

Looks good!

Original, point light, generic env:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_7/original_point_genericenv.png)

Modification, point light, generic env:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_7/modification_point_genericenv.png)

Looks good!

Original, point light, generic env:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_7/original_point_genericenv2.png)

Modification, point light, generic env:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_7/modification_point_genericenv2.png)

Much better. Problems:
* Some noise
* Some dark areas are left. Is that OK? In the paper there are also some dark areas left.

Original, point light, generic env:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_7/original_point_genericenv3.png)

Modification, point light, generic env:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_7/modification_point_genericenv3.png)


Again, much better. Problems:
* Some noise!
* Some dark areas are left. Is that OK? In the paper there are also some dark areas left.

Further work:
* Noise
* More simple test scenes and comparison with original with different camera and light setup
* Some complex scenes from paper for comparison
* Adjoint and cull check in bsdfwrapper
* Incoming/outgoing with point light

### Friday
* noise that appears on non-normal mapped surface is due to perturbed normal which is should but it is not equal to geometric normal. In this cases small threshold is introduced. If it is satisfied then modification is not used.

before:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_10_7/noise.png)

After:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_10_7/no_noise.png)