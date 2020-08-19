### PR stuff:
* align function call and constructor parameters
* https://github.com/appleseedhq/appleseed/wiki/Copyright-Notices
* untabify the whole file. The tab size is 4, indent is 4 as well and all tabs have to be spaces. Check the alignment afterwards.
* line widths: function parameters and other lines
* variables in blocks where used


### Tests
* Explore NaN values that occur using complex1_GL.
* Try Furnance test (after implementing glossyBRDF)

### General coding style
* Make the signatures of microfacet based modification functions as close as possible to existing functions.
  * If you're modifying a variable in a function, those variables are coming last.
* Remove unused white-spaces (spaces, indents, tabs, ...).
* Remove compiler warnings (e.g. unused variables).
* Remove repeating code.

