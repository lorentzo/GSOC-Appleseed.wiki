### Monday
* Refactoring masking and Heaviside.
* I am not entirely sure why those black regions exist. sample() returns values different than 0 in some cases, but still black regions exist. 

### Tuesday
* Dark shadows in original normal mapping are present because point light is too strong and causes shadows that can not be removed with weak environment light.
* My modification is somehow canceling evironment light. Explore this further.

### Wednesday
* reimplementation of masking and intersection probability function. Using only ordinary dot products and expression from the paper.
  * results are finally brighter then the original.
* Further work:
  * how intersection prob changes the highlights
  * check the modification factors.
  * focus on dark areas.

### Thursday
* fixing intersection probability function. 
  * using clamped dot for safe calculation.
* it seems that view vector is causing problems.
  * black areas apear when I change camera position but only environment light is used.

### Friday
* Outgoing and incoming vector directions were wrong after the specular reflection on tangent fact. I have fixed that.
* In some cases masking function returns negative values. 
  * Not sure yet why.
* Also in some cases sample() function returns negative values.
  * Connected with given outgoing direction.