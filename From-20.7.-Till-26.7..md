### Monday
* Focusing on color coding.
* Two ways:
  * value.m_glossy = DynamicSpectrum31f::from_array(values);
  * DynamicSpectrum<T, N>::set(foundation::Color<ValueType, 3>&, foundation::LightingConditions&, Intent)
* I was applying that on m_glossy
* Not working!

### Tuesday
* Continuing my work on color coding.
* After a lot of testing it seems that value should be applied to m_beauty which is the final, cumulative value.
* I have color-coded the IPO, IPTO and ITPO cases using: masking > 0 && lambda > 0

Example:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_21_7/microfacet_color_code_v(2%2C0%2C2)_l(0%2C0%2C1).png)
green is IPO, red is IPTO and yellow is ITPO case.

* Started working on color coding in mitsuba
* Future work:
  * finish color coding in mitsuba
  * compare the color coding made in appleseed with theory
  * compare the color coding from mitsuba to appleseed

### Wednesday
* I was using incoming and outgoing directions wrong. So, incoming is light direction and it corresponds to wo in paper (and mitsuba). outgoing is view direction and it corresponds to wi in paper (and mitsuba). Now I have fixed it for sample(), evaluate() and evaluate_pdf(). Also, I have fixed the usage of incoming and outgoing in BRDF evaluation() and sample().
* In not adjoint case (camera to light transport) as we have here, cos(incoming, perturbed) must be added to BRDF value. I was using outgoing instead of incoming. Now I have fixed it in evaluate() and sample().
* Heaviside in masking is missing in mitsuba code. I have sent mail to authors to see why.
  * EST: Sometimes you remove the Heaviside because you want to support something like glass where wi and wo might be in different sides of the surface
* For now it seems that cull check should be used as in microfacet modification as well. But I will have to check that further.
* While testing I have seen that evaluate() is called twice. In both cases outgoing is same and makes sense (view direction). But incoming is different in second call. In first call it makes sense (light direction) but in second case I don't understand what does the direction represents. Scene contains only one point light. This happens in original normal mapping as well.
  * EST: The second evaluate is probably because of MIS.
* Color coding in mitsuba and comparison with appleseed.
* Further work:
  * color code comparison with different angles
  * Heaviside: mail response
  * Cull
  * Suspicious faces in final renders investigation (theory)
  * check the cos(wi,wp) term contribution