# SCALE-MS data model

Tracked issue: https://github.com/SCALE-MS/scale-ms/issues/33

## Object Model

At the workflow level, the basic object model looks like this.

![class diagram](http://www.plantuml.com/plantuml/svg/dLJ1Yjim4BtxAqHEsu13pyQOfLqM0Ys5RNek4tkoKLTIX3G-XAt_lPeaGfRYlJI7sCoyD_FcQUH7J-1erAg2lIS7FOaV-pyO7ctx7QoLvhNhn7ibmkyzGYOX1pGa3n9TDLM9sYlmNhoWFusknztPuZrrgwr27UX0ycIsMQ4h_mbzxwJbTA3x8rXin6uCj2hLoRjG-7lun2Ma8NG7w3403kZGq4t2A8T6F8Tvq5aNKAdV3TX7iHReU7dnIlR8k8JOR2AS8lrPeXgMxF8yOZy90ngl4OrqF0rJDk4hqiCtsACIRtY-Z51bewq-RpRhbLZNzRNJdTrVJrg36MPkIsD7yetOyfFZbwX3FoeEl_1BZEV76irhvX9Pqwm9IydIXQ3Kjaoandd1kkuIgSnahCoPzczTpwV_o9cjyGHyU6sx0__MTHzjHE66ubDfn2-FxYUvWBitDox6aiCfcGnCMjQ5zZA_kfrvAd8ttXCGCBVSDvdTiD_fhfO3NZTt089gMh0srbzi78N-lvSvW5KquikPqBDTMOlrN4lyFB72kUOiCQTdYSBcwX7DC6hr3m00)

This object model is easily represented with schema based on simple structured data, and therefore easily serialized for portability or check-pointing.

This level of representation does not specifically address workflow state,
but some amount of state is appropriate to encode.
Namely, we allow that the *result* reference of a CommandInstance may
point to the current task if the result is not yet known, or it may
reference another object if the command has been deferred/dispatched or resolved to a concrete data instance.

![instance diagram](http://www.plantuml.com/plantuml/svg/ZL9TIyCm57tFhxZaQHiswEi8Ow0lU_1bx0_SfLUifabfRfMY_dUpjB5W9jYd0-VZt1ow3umz3wqLmbWC0Hx7Uz-swEg3YvGp11y2ujUuRk2mZVpXWexqH3r5Ef4zXS5Ex371XVuIeeoKTn8sLQc6ROuImfzVo32OoQfraRBRYPbSRE0ymqWC-8QDnREbdw1sBijshNFzQUnYsFnEuvtfYIadfWSKT-fFfV9fVz7oTwFC6wS5GUjiMDexvES4WctcRMllQBLEy1qRZl3wfBTARIHKLHmteHE6r__e7f1Hh0hXJGfOWvgklQP8raMn9rTVVgHl)

# Details

## opaque resources and modular typing

## futures

## identity and uniqueness; fingerprinting

## serialization and checkpointing

Some relevant proposals are documented in https://github.com/SCALE-MS/scale-ms/tree/scale-ms-8 but should be updated.