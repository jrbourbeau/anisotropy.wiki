<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>

## Motivation for Reference Map

The probability of measuring a cosmic-ray in IceCube, like many cosmic-ray detectors, depends on the local arrival direction of the cosmic-ray. That is, the detector response to an isotropic cosmic-ray arrival distribution is *not* isotropic. For example, due to the regular geometry of the IceCube detector there are lines of detectors for which there is a higher detector efficiency.

![Local detector coordinate distribution of events](https://dl.dropboxusercontent.com/u/73749948/site/wiki/local-coodinate-dist.png)

So measured cosmic-ray anisotropies can come from two sources: (1) a non-uniform detector response, and (2) astrophysical phenomena. In order to decouple these two effects and measure just the astrophysical sources, it is necessary to determine the detector response to an isotropic sky. This detector response to an isotropic sky will usually referred to as the *reference map*. The residual map between the detected skymap and the reference map will be the cosmic-ray anisotropy due to non-detector effects.

Ideally, simulation could be used to establish the detector response to an isotropic sky. However, detector simulations are precise down to the level of a few percent, whereas the observed anisotropy has amplitudes on the order of 10^-3. So another method must be deployed in order to construct the reference map.

## Time-Scrambling Algorithm
