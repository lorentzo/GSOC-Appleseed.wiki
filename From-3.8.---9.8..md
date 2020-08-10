### Monday
Area light testing with new normal map:

Mitsuba original and microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_3_8/mitsuba_original_circle5_metal_area_sample1.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_3_8/mitsuba_microfacet_circle5_metal_area.png)

Appleseed original and microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_3_8/appleseed_original_circle5_metal_area.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_3_8/appleseed_microfacet_circle5_metal_area.png)

Color coding evaluate() function in both modifications gave the same results. 
Color coding for sample() can not be compared. In mitsuba, sample() is not implemented as in Equation 23.

### Tuesday
* Problem with "brightness jump" is connected with ITPO case in sample(). 

### Wednesday
Problem with ITPO case in sample() and the goal of comparing the implementation of sample() in mitsuba with the paper turned out to be connected. 

I have turned to investigate the implementation of sample() in mitsuba. It turned out that this implementation can not be directly compared with analytical 2nd order scattering (Equation 23 in the paper). It has to be compared with the random walk with a specular tangent facet (Algorithm 2 in the paper). The reason for that is the IPTO case in Equation 2 can not be applied directly to modification of sample(). That is, IPTO case requires evaluation of BRDF with reflected incoming direction while in sample() only outgoing direction is given, then incoming is calculated later. Also, my ITPO case implementation in sample() was also suspicious to @franz 

After investigating the Algorithm 2 in more depth and implementation of sample() in mitsuba, the implementation in mitsuba made more or less sense. I say "more or less" because Algorithm 2 is for arbitrary amounts of scattering while implementation in mitsuba is 2nd order. The idea is that for sample() we have two major cases. First case is if outgoing hits perturbed facet and other case is if outgoing hits tangent facet. This is decided with intersection probability of outgoing direction with the perturbed facet and randomly generated number (ln 4 in Algorithm 2). If intersection with perturbed facet is true then BRDF is sampled with outgoing direction and depending on sampled incoming shadowing is applied. If intersection with tangent facet is true, then BRDF is again sampled but with reflected outgoing direction (this is because perturbed facet contains real BRDF and tangent facet is just mirror/specular), again using calculated incoming the shadowing is calculated. Using this idea, I have reimplemented my sample(). And the results with brightness jump seem solved:

Appleseed:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_5_8/appleseed_microfacet_metal_area_circle_fixed_final.png)
![]()https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_5_8/appleseed_microfacet_metal_area_simple6_fixed_final.png

Mitsuba:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_5_8/mitsuba_metal_microfacet_simple6_area.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_5_8/mitsuba_microfacet_circle_area_metal_r0.09.png)

Notes:
Analytical 2nd order scattering (Equation 2 in the paper) are used for evaluate() and evaluate_pdf().

Re-implementation of sample() modification is based on Algorithm 2 but it is implemented specifically for 2nd order scattering. Why is random number used to decide intersection?

More complex normal map comparison:

Appleseed original and microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_5_8/appleseed_original_complex1_area.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_5_8/appleseed_microfacet_metal_area_complex1_fixed_final.png)

Mitsuba original and microfacet:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_5_8/mitsuba_original_complex1_metal_area_fixorient_x-1.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_5_8/mitsuba_microfacet_complex1_metal_area_fixorient.png)

Now it all looks just fine!

There are several things I am planning to do:
* Update my journal (I have been quite focused on the sample() lately).
* More testing! This includes creating scenes with different/complex normal maps but also using current test scenes with different parameters (materials, lights, camera).
* Finally adding switch/keyword in OSL proposed by @est which can be used to choose original or microfacet based normal mapping. Currently, this switch is in BRDF InputValues/metadata now it has to be extended to OSL "metadata".
* Preparing test scenes and its dependencies for PR.
* Making code pretty (guidelines), return to small todos/notes, and issues. 
* Cleaning up the branch with code (2nd order microfacet normal mapping) and preparing it for review/PR.

Lars:
* prepare code for PR.
* think about final report.

### Thursday
Further testing. Problem appeared: if geometry is not in x-y axis. Tangent calculation was wrong. The solution:
* construct basis around original shading normal
* transfrom perturbed normal to local space using original basis
* calculate tangent as: tangent = perturbed(-x,0,-z)
* transform local tangent to world using original basis.

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_6_8/microfacet_cubescene_metal_point5_r0.5_wrong_tangent_mark.png)
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/results_6_8/appleseed_microfacet_cubescene_metal_point5_r0.5test.png)

### Friday
Working with OSL.

Normal map material construction with OSL can be done using max OSL shaders (color_texture and normal_map).

It turned out that OSL metadata can't be accessed from bsdfwrapper for finding out the microfacet normal mapping flag. This is becase void* is pointing to block of memory which should be unpacked using structure known only at BSDF level.

### Sunday

Solution for finding microfacet normal mapping flag.
Adding microfacet flag in material metadata. Material metadata can be accessed from local_geometry in bsdfwrapper.