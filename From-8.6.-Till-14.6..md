### Monday
* Most of the artefacts are now removed.
  * The problem was how was the cos(theta) and sin(theta) calculated, where theta is angle between vector and basis normal.
  * I have used manually calculated cos(theta) and sin(theta) using vector in question and basis normal.

My modification:
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_8_6_2020/8_6.png)

Existing: 
![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_8_6_2020/default2.png)

* Further work:
  * figure out why existing normal mapping black areas exist.

### Tuesday
* Using simpler test scene for testing.
* It seems the most error is produced in `evaluate()` for i->p->o path.
* It seems that `sample()` is used only for calculating the incoming direction.
* Partially, `pdf()` is causing errors too.
