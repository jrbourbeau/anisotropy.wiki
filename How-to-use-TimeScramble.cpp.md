

*Note:* before you can run the time-scrambling code you'll need to make sure that all the necessary software it depends on can be run. This means ROOT, HEALPix, boost, and the Astro IceCube metaproject. What follows assumes that these dependencies are already taken care of. For more information, see the timescramble [README](https://github.com/jrbourbeau/anisotropy/tree/master/timescramble).

===

`TimeScramble.cpp` uses the boost [program_options](http://www.boost.org/doc/libs/1_60_0/doc/html/program_options.html) library to manage command line options. A list of all possible options can be obtained by running `./timeScramble --help` in the command line. The output is shown below. 
```
Allowed options:
  -h [ --help ]         Produce help message
  -v [ --version ]      Display the version number
  -o [ --overwrite ]    Overwrite existing maps and .fit files
  --batchfile arg       Text file with input root filenames
  --batch_idx arg       Line number to read in txt file
  --outbase arg         Base name for outfile
  --outdir arg          Path to directory for outfile
  --config arg          Detector configuration
  --integrationtime arg Integration time in hours
  --method arg          Sidereal, Anti, Solar, Extended
  --spline arg          File containing spline tables
  --filter arg          Filter for IceTop data
  --comp arg            Comp bins
  --sbins arg           S125 bins
  --emin arg            Minimum reconstructed energy
  --ebins arg           Energy bins
```

Implementing these options can be done via the command line, e.g. 
`./timeScramble --config IC86-2012 --outbase IC86-2012_24H_Sidereal --integrationtime 24 --method Sidereal --batchfile rootfiles.txt --outdir ~/maps`. A few things to note. First, the "batchfile" option is the file that the code opens to find all of the data files to be analyzed. The batch file should be formatted with each line containing the path to a data file. For example, 
```
~/anisotropy/datafiles/file1.root
~/anisotropy/datafiles/file2.root
~/anisotropy/datafiles/file3.root
~/anisotropy/datafiles/file4.root
``` 

Second, the "outdir" options is the directory where the resulting .fits files will be saved, and the "outbase" options is the base name for the corresponding .fits maps. The "config" option is simply the detector configuration (e.g. IC86-2012, IT73, etc.). The "method" options specifies the coordinate system you would like the maps to be in. 


At this point, you can run the time-scrambling code in batches (i.e. whatever files are specified in the batch file). However, there is a python script, [`mapMaker.py`](https://github.com/jrbourbeau/anisotropy/wiki/How-to-use-mapMaker.py) that will conveniently retrieve all the data files of a specified detector configuration, sort them up into batch files (you may specify how many .root files you would like in each batch file), and then submit each of these batch files to HTCondor automatically.  


Finally, you'll need some data to analyze. Specifically, a .root file containing IceCube/IceTop data. For a sample file, see `sample_data.root` in the timescramble directory.