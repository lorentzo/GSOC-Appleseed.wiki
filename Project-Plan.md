## Community Bonding: May 4, 2020 - June 1, 2020
* Spend time learning more about community.
* Spend time learning more about the codebase.
* Learn about microfacet theory from Walter et al. [3], Schüssler et al. [4], and Heitz [5]. As a base bibliography that should certainly expand.
* Examine source code from Mitsuba renderer, Unity blog [6].
* Figure out the minimal working example: from C++ implementation to OSL
* Project refining according to Schüssler et al. [4]

## Coding and research #1: June 1, 2020 - June 29, 2020
### week #1 June 1 - June 7
  * RESEARCH
    * Section 4 from the paper with special attention to equations: 6,7,8,9,13.
      * Aim: theoretical analysis of microfacet profile, distribution of normals, projected areas, intersection probabilities.
    * Section 5 from the paper with special attention to equations: 15,16,17.
      * Aim: understanding single scattering and 2nd order scattering model.
    * Section 6 from the paper with special attention to equation 23.
      * Aim: understanding analytical expression for 2nd order scattering microfacet based model with specular tangent facet.
  * DEVELOPMENT
    * Investigate supplemental code from mitsuba (default model: `normalmap_microfacet_default`).
      * Aim: understanding the implementation 2nd order scattering microfacet based model with specular tangent facet for `sample()`, `evaluate()`, `pdf()`.
    * Modification of `metalBRDF` in appleseed.
      * Aim: implement 2nd order scattering microfacet based model with specular tangent facet for `sample()`, `evaluate()`, `pdf()`.
  * TESTING
    * Using basis modifier test scenes for evaluating the code.
  * EVALUATION & DOCUMENTATION
    * Evaluation of work that has been done and further adaptation of the project plan.
    * Documentation of work: github wiki.
  * MEETING
      * Mentor.

### week #2 June 7 - June 14
  * RESEARCH
    * Section 4 from the paper with special attention to equations: 6,7,8,9,13.
      * Aim: theoretical analysis masking functions.
    * Section 5 from the paper with special attention to equations: 15,16,17.
      * Aim: understanding single scattering and 2nd order scattering model.
    * Section 6 from the paper with special attention to equation 23.
      * Aim: understanding analytical expression for 2nd order scattering microfacet based model with specular tangent facet.
  * DEVELOPMENT
    * Investigate supplemental code from mitsuba (default model: `normalmap_microfacet_default`).
      * Aim: understand 2nd order scattering microfacet based model with specular tangent facet implementation of `sample()`, `evaluate()`, `pdf()`.
    * Modification of `metalBRDF`.
      * Aim: 2nd order scattering microfacet based model with specular tangent facet implementation for `sample()`, `evaluate()`, `pdf()`. Checking the correctness of the implementation.
  * TESTING
      * Test scenes: basis modifiers test scenes with different textures.
  * EVALUATION & DOCUMENTATION
      * Evaluation of work that has been done and further adaptation of the project plan.
      * Documentation of work: github wiki.
  * MEETING
      * Mentor.

### week #3 June 15 - June 21
  * RESEARCH
    * Section 5 from the paper with special attention to equations: 15,16,17.
      * Aim: understanding single scattering and 2nd order scattering model.
      * Aim: understanding higher-order scattering.
    * Section 6 from the paper with special attention to equation 23.
      * Aim: understanding analytical expression for 2nd order scattering microfacet based model with specular tangent facet.
      * Aim: understanding non-analytical expression for 2nd order scattering microfacet based model with specular tangent facet (starting with random walk).
  * DEVELOPMENT
      * Investigate supplemental code from mitsuba (default model: `normalmap_microfacet_default`).
        * Aim: understand 2nd order scattering microfacet based model with specular tangent facet implementation of `sample()`, `evaluate()`, `pdf()`.
      * Modification of `metalBRDF`.
        * Aim: 2nd order scattering microfacet based model with specular tangent facet implementation for `sample()`, `evaluate()`, `pdf()`. 
        * Enhancing code: better integration, removing repetitions, reusability.
  * TESTING
      * Test scenes: basis modifiers test scenes with different textures.
      * Adding new scenes similar to basis modifiers scenes.
  * EVALUATION & DOCUMENTATION
      * Evaluation of work that has been done and further adaptation of the project plan.
      * Documentation of work: github wiki.
  * MEETING
      * Mentor.

### week #4 June 22 - June 28
  * RESEARCH
    * Section 5 from the paper with special attention to equations: 15,16,17.
      * Aim: understanding higher-order scattering.
    * Section 6 from the paper with special attention to equation 23.
      * Aim: non-analytical expression for 2nd order scattering microfacet based model with specular tangent facet (algorithm 2).
  * DEVELOPMENT
      * Investigate supplemental code from mitsuba (default model: `normalmap_microfacet_default`).
        * Aim: understand 2nd order scattering microfacet based model with specular tangent facet implementation of `sample()`, `evaluate()`, `pdf()`.
      * Modification of `glossyBRDF`.
        * Aim: 2nd order scattering microfacet based model with specular tangent facet implementation for `sample()`, `evaluate()`, `pdf()`.
        * NOTE: if it proves more convenient, development of metalBRDF for usage in OSL (see later weeks) can be done before modification of `glossyBRDF`. After that, modification of `glossyBRDF` should be made.
  * TESTING
      * Test scenes: basis modifiers with diferent textures.
  * EVALUATION & DOCUMENTATION
      * Evaluation of work that has been done and further adaptation of the project plan.
      * Documentation of work: github wiki.
  * MEETING
      * Mentor.

## Evaluation #1: 29 June - July 3, 2020
  * EVALUATION & DOCUMENTATION
      * Evaluation of work.
      * Documentation of work: github wiki.
  * MEETING
      * mentor
  * GSOC
      * evaluation mail.
 
## Coding and research #2: June 29 - July 27, 2020
### week #5: June 29 - July 5
  * RESEARCH
    * Section 5 from the paper with special attention to equations: 15,16,17.
      * Aim: understanding higher-order scattering (algorithm 1)
    * Section 6 from the paper with special attention to equation 23.
      * Aim: non-analytical expression for 2nd order scattering microfacet based model with specular tangent facet (algorithm 2) and derivation of analytical expression.
  * DEVELOPMENT
      * Investigate supplemental code from mitsuba (default model: `normalmap_microfacet_default`).
        * Aim: understand 2nd order scattering microfacet based model with specular tangent facet implementation of `sample()`, `evaluate()`, `pdf()`.
      * Modification of `glossyBRDF`.
        * Aim: 2nd order scattering microfacet based model with specular tangent facet implementation for `sample()`, `evaluate()`, `pdf()`.
        * Aim: finishing code, testing.
  * TESTING
      * Test scenes: basis modifiers.
  * EVALUATION & DOCUMENTATION
      * Evaluation of work that has been done and further adaptation of the project plan.
      * Documentation of work: github wiki.
  * MEETING
      * mentor

### week #6: July 6 - July 12
  * RESEARCH
    * Section 5 from the paper with special attention to equations: 15,16,17.
      * Aim: understanding higher-order scattering (algorithm 1)
    * Section 6 from the paper with special attention to equation 23.
      * Aim: non-analytical expression for 2nd order scattering microfacet based model with specular tangent facet (algorithm 2) and derivation of analytical expression.
  * DEVELOPMENT
      * Investigate supplemental code from mitsuba (default model: `normalmap_microfacet_default`).
        * Aim: understand 2nd order scattering microfacet based model with specular tangent facet implementation of `sample()`, `evaluate()`, `pdf()`.
      * Modification of `glossyBRDF`.
        * Aim: 2nd order scattering microfacet based model with specular tangent facet implementation for `sample()`, `evaluate()`, `pdf()`.
        * Aim: enhancing code (removing repetitive code, better integration, readibility, checking for Appleseed code guidlines, reusability)
  * TESTING
      * Test scenes: basis modifiers.
      * Adding additional test scenes with geometry and normal maps from the paper.
  * EVALUATION & DOCUMENTATION
      * Evaluation of work that has been done and further adaptation of the project plan.
      * Documentation of work: github wiki.
  * MEETING
      * Mentor.

### week #7: July 13 - July 19
  * RESEARCH
    * Section 5 from the paper with special attention to equations: 15,16,17.
      * Aim: understanding higher-order scattering (algorithm 1)
    * Section 6 from the paper with special attention to equation 23.
      * Aim: non-analytical expression for 2nd order scattering microfacet based model with specular tangent facet (algorithm 2) and derivation of analytical expression.
  * DEVELOPMENT
      * Modification of `metalBRDF` and `glossyBRDF` for usage in OSL. This means the usage of `keyword` which serves as a flag if microfacet based normal mapping is used.
  * TESTING
      * Testing OSL closures for metal and glossy.
  * EVALUATION & DOCUMENTATION
      * Evaluation of work: work that has been done and adaptation of further plan.
      * Documentation of work: github wiki.
  * MEETING
      * Mentor.

### week #8: July 20 - July 26
  * RESEARCH
    * Sections 5 and 6 from the paper with special attention to equations 23.
      * Aim: understanding which parts of 2nd order scattering microfacet based model with specular tangent facet model can be reused for creating general-case helper class for microfacet based normal mapping.
  * DEVELOPMENT
    * Continue `metalBRDF` and `glossyBRDF` modification for usage in OSL.
    * Based on modifications made on `metalBRDF` and `glossyBRDF` figure out which parts can be reused for creating general-case helper class for microfacet based normal mapping which could be then incorporated in other BRDFs.
  * TESTING
      * `metalBRDF` and `glossyBRDF` on different test scenes.
      * `metal` and `glossy` OSL closures.
  * EVALUATION & DOCUMENTATION
      * Evaluation of work.
      * Documentation of work: github wiki.
  * MEETING
      * mentor

## Evaluation #2: July 27 - 31, 2020
  * EVALUATION & DOCUMENTATION
      * Evaluation of work.
      * Documentation of work: github wiki.
  * MEETING
      * Mentor.
  * GSOC
      * evaluation mail.

## Coding and research #3: July 27 - August 24, 2020
* By now, all minimal contributions should be done:
  * If all minimal contributions ARE NOT done, then evaluations of work done per week so far will result in a different plan that can not be known now. That is, the plan will be different from what follows. The following plan will be made with the assumption that all minimal contributions are done.
  * If all minimal contributions ARE done, then the following decision is to be made: should we concentrate on higher-order scattering model or apply microfacet based normal mapping on other specific BRDFs or should we create a general-case helper class for microfacet based normal mapping (2nd order, specular tangent). All fall in additional contributions. The following plan will describe what steps are required for a higher-order scattering model which requires more planning.

### week #9: July 27 - August 2
* RESEARCH
  * Investigate higher-order (multiple-scattering), algorithm 1 (random walk), and related sections.
  * Investigate code given as a supplement.
  * Find other solutions for performing multiple-scattering.
* DEVELOPMENT
  * Modification of metalBRDF for higher-order using existing code in Appleseed or using the code given in a supplement.
* TESTING
  * Higher-order scattering model on basis modifier test scenes (existing and new)
* EVALUATION & DOCUMENTATION
  * Evaluation of work.
  * Documentation of work: github wiki.
* MEETING
  * Mentor.

### week #10: August 3 - August 9
* RESEARCH
  * Investigate higher-order (multiple-scattering), algorithm 1 (random walk), and related sections.
  * Investigate implementation of random walk implementation in Appleseed.
  * Investigate code given as a supplement.
  * Find other solutions for performing multiple-scattering.
* DEVELOPMENT
  * Modification of metalBRDF for higher-order using existing code in Appleseed or using the code given in a supplement or code that is found.
* TESTING
  * higher-order scattering model on basis modifier test scenes.
* EVALUATION & DOCUMENTATION
  * Evaluation of work.
  * Documentation of work: github wiki.
* MEETING
  * Mentor.

### week #11: August 10 - August 16
* RESEARCH
  * Investigate higher-order (multiple-scattering), algorithm 1 (random walk) and related sections.
  * Investigate implementation of random walk implementation in Appleseed.
  * Investigate supplemental code.
  * Investigate found methods for multiple-scattering.
* DEVELOPMENT
  * Modification of metalBRDF for higher-order using existing code in Appleseed or using the code given in a supplement or code that is found.
* TESTING
  * higher-order scattering model on basis modifier test scenes.
* EVALUATION & DOCUMENTATION
  * Evaluation of work.
  * Documentation of work: github wiki.
* MEETING
  * mentor

### week #12: August 17 - August 23
* RESEARCH
  * Investigate higher-order (multiple-scattering), algorithm 1 (random walk) and related sections.
  * Investigate implementation of random walk implementation in Appleseed.
  * Investigate supplemental code.
  * Investigate found methods for multiple-scattering.
* DEVELOPMENT
  * Modification of metalBRDF for higher-order using existing code in Appleseed or using the code given in a supplement or code that is found.
* TESTING
  * higher-order scattering model on basis modifier test scenes.
* EVALUATION & DOCUMENTATION
  * Evaluation of work.
  * Documentation of work: github wiki.
* MEETING
  * Mentor.

## Code submission: August 24 - 31, 2020
### Week #13: August 23 - August 31
* DEVELOPMENT
    * Perform final bug fixing procedures.
* TESTING
    * Perform final tests on existing test scenes.
    * Optionally create some new test scenes for testing.
* EVALUATION & DOCUMENTATION
    * Evaluation of work: future work.
    * Documentation of work: turning github wiki into more readable documentation.
* MEETING
    * Mentor.
* GSOC
  * "GSoC students submit their code, project summaries, and final evaluations of their mentors"

## Mentor submission: August 31 - September 6, 2020
### week #14: August 31 - September 6
* GSOC:
  * "GSoC mentors review student code samples and determine if the students have successfully completed their project "

## Results: September 8, 2020
### Day: 25 September 8

### References

[1] Raymond, B., Guennebaud, G., & Barla, P. (2016). Multi-scale rendering of scratched materials using a structured SV-BRDF model. ACM Transactions on Graphics (TOG), 35(4), 1-11.

[2] Jakob, W., Hašan, M., Yan, L. Q., Lawrence, J., Ramamoorthi, R., & Marschner, S. (2014). Discrete stochastic microfacet models. ACM Transactions on Graphics (TOG), 33(4), 1-10.

[3] Walter, B., Marschner, S. R., Li, H., & Torrance, K. E. (2007). Microfacet Models for Refraction through Rough Surfaces. Rendering techniques, 2007, 18th.

[4] Schüssler, V., Heitz, E., Hanika, J., & Dachsbacher, C. (2017). Microfacet-based normal mapping for robust Monte Carlo path tracing. ACM Transactions on Graphics (TOG), 36(6), 1-12.

[5] Heitz, E. (2014). Understanding the masking-shadowing function in microfacet-based BRDFs.

[6] Unity blog, (2017). Microfacet-based Normal Mapping for Robust Monte Carlo Path Tracing. URL: https://blogs.unity3d.com/2017/10/02/microfacet-based-normal-mapping-for-robust-monte-carlo-path-tracing/

[7] Mikkelsen, Morten S. "Microfacet Based Bidirectional Reflectance Distribution Function." (2009).