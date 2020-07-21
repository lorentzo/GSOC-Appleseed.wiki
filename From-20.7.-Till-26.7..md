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
