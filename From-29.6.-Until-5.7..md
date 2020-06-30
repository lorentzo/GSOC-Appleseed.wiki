### Monday
* Refactoring masking and Heaviside.
* I am not entirely sure why those black regions exist. sample() returns values different than 0 in some cases, but still black regions exist. 

### Tuesday
* Dark shadows in original normal mapping are present because point light is too strong and causes shadows that can not be removed with weak environment light.
* My modification is somehow canceling evironment light. Explore this further.