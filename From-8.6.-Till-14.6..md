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

Eixisting normal map:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/968_default.png)

Modification:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/968.png)

Existing normal map (light to the right):

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/9611-Ldef.png)

Modification:

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/969-L.png)

Light position in not changing the artefacts.

Different camera positions do not change the artefacts.

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/9630.png)

![](https://github.com/lorentzo/GSOC-Appleseed/blob/master/metalBRDF/results_9_6_2020/9631.png)