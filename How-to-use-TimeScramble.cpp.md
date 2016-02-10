First things first, you'll need some data. Specifically, a .root file containing IceCube/IceTop data. For a sample file, see `sample_data.root` in the _____ repository.

`TimeScramble.cpp` uses the boost [program_options](http://www.boost.org/doc/libs/1_60_0/doc/html/program_options.html) library to manage command line options. A list of all possible options can be obtained by running `./timeScramble --help` in the command line. The output is shown below. 
```
optional arguments:
  -h, --help            show this help message and exit
  --num NUM_POINTS_USED
                        Number of points to be used
  --lowb LOWER_BOUND    Use extended lower bound
```