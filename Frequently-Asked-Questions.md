### Frequently Asked Questions

These are questions we have or expect to frequently answer through support channels such as the GitHub issue tracker.

**1. Why does Subterran define StMath.Tau and use it rather than Math.PI?**

Tau is preferred when using radians, because you can express your degrees as an amount of a circle.
For example, `0.5f * StMath.Tau` is half a circle, but `0.5f * Math.PI` is a quarter instead.