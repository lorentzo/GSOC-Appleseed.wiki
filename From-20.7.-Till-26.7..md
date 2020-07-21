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