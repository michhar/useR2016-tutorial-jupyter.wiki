Welcome to the useR2016-tutorial-jupyter wiki!

### Local Install w/ Anaconda
	1. Install miniconda3 - http://conda.pydata.org/miniconda.html
		a. This will install python 3.5
		b. 32-bit
		c. Added to path, but not register as default
	2. Install r-essentials - http://anaconda.org/r/r-essentials
	3. Conda install jupyter
		a. Cmd prompt: conda install jupyter
	4. To install python 2.7 (Optional)
		a. conda create --name python2 python=2
		b. This installs into C:\Miniconda3\envs\python2\ so I added this to system path
		c. Add python2.7 to kernelspec
			i. activate python2
			ii. ensure ipython2 is installed in python2 env
			iii. c:\Miniconda3\envs\python2\Scripts\ipython2.exe kernel install --name python2 --display-name "Python 2"
			iv. deactivate
	5. Cmd prompt: jupyter notebook
	6. In an R notebook confirm a user R lib path is in .libPaths() and if need to add do: 
	.libPaths(c(.libPaths(), "C:/Users/michhar/Documents/R/win-library/3.2"))
