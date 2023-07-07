# SCALE-MS Software: design and discussion

_wiki hint: see [[UML]] notes_

## Design

* [[User Interface]]
* [[Data model]]
* [[Execution model]]
* [[Caveats and Implementation Details]]

UVa drafted a software requirements specification for a framework to support optimized dispatching and execution of data flow scripting which is still considered reasonably correct, but not necessarily useful. See https://scale-ms.readthedocs.io/en/scale-ms-11/dataflow.html#software-requirements-specification for formatted content or https://github.com/SCALE-MS/scale-ms/pull/20 for PR history.

## Targets and goals

### High impact optimization targets

*

### High impact usability targets

*

### Case studies

* [[Ensemble Tool Kit | EnTK]]: lessons learned, and goals for a replacement framework.
* [[gmxapi]]: separating the GROMACS-centric parts from the generic ensemble data flow functionality.

### Active efforts

* Unify syntax for known work flows. See, for example,
    * issue https://github.com/SCALE-MS/scale-ms/issues/7
    * pull requests https://github.com/SCALE-MS/scale-ms/pull/45
    * pull requests https://github.com/SCALE-MS/scale-ms/pull/46
* Develop some work flow scripts with/for early adopters. issue https://github.com/SCALE-MS/scale-ms/issues/29
* [[exec]]: subprocess / cli tool wrapper.
* [[workflow metadata]]: work flow state management.
* TODO: Describe / curate the following:
    * https://github.com/SCALE-MS/scale-ms/issues/33
    * https://github.com/SCALE-MS/scale-ms/issues/38
    * https://github.com/SCALE-MS/scale-ms/issues/53
    * https://github.com/SCALE-MS/scale-ms/issues/54
    * https://github.com/SCALE-MS/scale-ms/issues/55
* Demo functionality is described at [[User-Interface#scripting]] with links to more detail on individual functional areas.

## Licensing

* New software products are to be licensed under LGPL2.
* API specifications are to be released under MIT license to permit alternative implementations.
