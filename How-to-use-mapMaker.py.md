**Purpose:** Run `TimeScramble.cpp` en masse (automatically submitted to HTCondor&mdash;if desired).


*Note:* This code can submit jobs to HTCondor, thus it utilizes code in the [npx4](https://github.com/jrbourbeau/npx4) directory. Before running `mapMaker.py`, make sure these dependences are taken care of. 

===

`mapMaker.py` uses the [argparse module](https://docs.python.org/3/library/argparse.html) of the python standard library to manage command-line interfaces. A list of all possible options can be obtained by running `./mapMaker.py --help` in the command line. The code will output the following to your terminal:

```
usage: mapMaker.py [-h] [-c CONFIG] [-n NBATCH] [-t INTEGRATIONTIME]
                   [-m METHOD] [-f FILTER] [--sbins [SBINS [SBINS ...]]]
                   [--comp [COMP [COMP ...]]] [--emin EMIN]
                   [--ebins [EBINS [EBINS ...]]] [-o OUTDIR] [--test]
                   [--b0 B0] [--batchfile BATCHFILE] [--overwrite]

Makes daily healpix maps using time-scrambling code

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Detector configuration [IC59,IT73,IC86-III...]
  -n NBATCH, --nBatch NBATCH
                        Number of files to run per submission batch
  -t INTEGRATIONTIME, --integrationtime INTEGRATIONTIME
                        Integration time (in hours)
  -m METHOD, --method METHOD
                        Time transformation method [Sidereal, Anti, Solar,
                        Extended]
  -f FILTER, --filter FILTER
                        IceTop filter to apply [STA3|STA8|NotSTA8]
  --sbins [SBINS [SBINS ...]]
                        Option to do all s125 bins
  --comp [COMP [COMP ...]]
                        Option to do all composition maps
  --emin EMIN           Optional minimum reconstructed energy value
  --ebins [EBINS [EBINS ...]]
                        Option to do all energy bins
  -o OUTDIR, --outdir OUTDIR
                        Destination directory for output files
  --test                Option for running off cluster to test
  --b0 B0               Starting batch number
  --batchfile BATCHFILE
                        Name for output file containing file lists
  --overwrite           Option to overwrite existing map files
```

The `--config`, `--integrationtime`, `--method`, and `--outdir` options are the same as the corresponding options for `TimeScramble.cpp`.