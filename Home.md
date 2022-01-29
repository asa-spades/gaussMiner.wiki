Welcome to the gaussMiner wiki!
## About: 
Written in python 3
* This script was written to data mine Gaussian log files.  Originally I wanted to create a database, but the code turned out to be very useful for routine log file parsing tasks and making coordinate files.  

Some of its functions are listed below:
* --XYZs flag produces .xyz files from final coordinates in Gaussion log file with free energy in Hartree in the comment line (no guarantee about imaginary frequencies or stationary points, someone could add that field later)
* --latexXYZ produces xyz coordinates for all files in LaTeX tabular format (use the longtable package to cross page breaks with tables).  This was helpful for dropping into manuscript SIs or thesis documents.  
* --gjf creates new Gaussian input files from final coordinates.  I think this will come in handy quite often especially if restoring old projects from which only log files were saved.
* --dataBase creates a csv file with someone of the physicochemical properties scraped for (It should be pretty easy to modify existing code to scape for pretty much any other properties in the logFile).  

The dataBase flag currently produces free energy, scf energy, alpha occ. HOMO / LUMO, HOMO-1 number, and beta occ. HOMO / LUMO (for unrestricted systems).
In the future I would really like the code to report molecular formulas, scan the configuration space for explicit water molecules and report those as another fileobject property.  
 
I'm graduating soon so I'm putting up the jupyter notebook I've been using to work on it in case it helps anyone else work on this code.

## Usage:

python gaussMiner.py '<glob_pattern>' --dataBase --latexXYZ --XYZs --gjf

* any of the above flags can be left off if you don't want the corresponding file(s) to be produced.
* the glob expression pattern must be enclosed in quotes (e.g. '*.log') to keep the shell from expanding wildcards etc before the python code can run it.

### Example:
python gaussMiner.py 'HSO4\*3W\*log' --XYZs


