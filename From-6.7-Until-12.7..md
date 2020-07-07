### Monday
* masking function in sample() causes the dark areas.
* evaluate() for dark areas always gives 0. Therefore, sample() is important for solving that.

### Tuesday
* I have completely rewritten the sample() function. So it has a form without any simplifications similar to equation 23.
* I have refactored evaluate() and evaluate_pdf() so that is not using additinal checks which should enhance the peformance.
* I have made this to make sure that additional code is not introducing some wrong values.
* Good side is those dark areas are not existing anymore. But unfortunately, this resulted in a much darker image. That led me to investigate if the usage of outgoing and incoming directions is correct. 
* I got interested again by what actually wi and wo represents in the paper. This is important because the intersection probability function and masking function depend on those. On first it seems that wi is outgoing and wo outgoing, but later I think that authors are not consistent with notation, similar as there was confusion with ordinary and clamped dot. I will ask the authors about this.
