# timescramble
**TimeScramble.cpp**

Computes the data, background, and local coordinate HEALPix maps of the cosmic ray arrival direction.

**SimpleDST.h** & **SimpleDST.cc**

SimpleDST class used in `TimeScramble.cpp` to set up a TChain containing the information in data .root files.

**mapMaker.py**

Runs `TimeScramble.cpp` with options in batch (will even submit jobs to HTCondor, if desired).

# mapfunctions
**plotFITS.py**

Plotting script. `plotFITS.py` plots HEALPix maps (.fits files) with a multitude of options. _Note:_ many of the more complex features of this code (e.g. map smoothing, spherical harmonic fitting, etc.) are called from `mapFunctions.py`.

**mapFunctions.py**

Contains several functions used to manipulating HEALPix maps (e.g. masking, smoothing, multipole fitting, etc). This file acts as a place where many functions are centrally stored and then can be accessed by several other different scripts. In particular, `plotFITS.py` makes use of this file.

**projFunctions.py**

Contains several functions used for projecting maps. For instance, averaging a relative intensity map over declination to obtain relative intensity as a function of right-ascension.

**proj1d.py**

Something.

# ShowerLLH
# icesim
# topsim
<p align="center">
    <img src='https://dl.dropboxusercontent.com/u/73749948/IceCubeGen2-BW.png' width="40%">
</p>
