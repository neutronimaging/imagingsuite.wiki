\section{Reconstructing from the command line}\label{sec_cmdline}
In addition to the GUI you can also start MuhRec from the command line. This can done by typing
\begin{verbatim}
muhrec3 -f parameters.xml
\end{verbatim}
The file parameters.xml contains all settings needed for the reconstruction.
This is also the same type of files written by GUI. In appendix
\ref{sec_fileformat} an example of the parameter file is given.

The command line option is useful for batch reconstructions. The parameter files
for all reconstruction jobs can be prepared with the GUI. In some cases there
are only a few parameters that change between the data sets. In this case you can add these parameters on the command line using the format:
\begin{verbatim}
muhrec3 -f parameters.xml block1:parameter1=value1 block2:parameter2=value2 
\end{verbatim}
The \verb+block+ is the xml block in the parameter file (userinformation, system, projections, matrix) and \verb+parameter+ is the parameter you want to modify with \verb+value+.  Please note that each parameter argument must be a single string each space will be interpreted as delimiter for a new argument. Therefore if you want to change an array parameter you have to use "\ldots" to enclose the argument.  Eg.
\begin{verbatim}
muhrec3 -f parameters.xml "projections:roi=10 10 100 100" 
\end{verbatim}
Muhrec use less memory when it is operated in CLI mode. 

\subsubsection{Invoking Muhrec from a script}
Sometimes it is convenient to use a script to run muhrec. Here is an example using python. The example uses the CLI interface, which may not be the best way but at least it solves the problem.
\begin{verbatim}
#!/usr/bin/env python

print("Processing some frames.")

projpath="/Volumes/DataDisk/P20140142"
destpath=projpath+"/04_evaluation/20141126"
muhrec="/Users/kaestner/Applications/muhrec3.app/Contents/MacOS/muhrec3"
cfgpath=projpath+"/04_evaluation/20141126/recon_roots.xml"

from subprocess import call
from math import fmod
firstproj=1;
firstframe=0
lastframe=3
for i in range(firstframe,lastframe) :
	# select projection sub set
	firstindex="projections:firstindex="+str(firstproj+i*180)
	lastindex="projections:lastindex="+str(firstproj+(i+1)*180)
	# set file mask for the slices
	matrixname="matrix:matrixname=frame_"+("%04d" % i)+"-slice_####.tif"
	# adjust the reconstruction angles to alternating between 0-180 and 180-360
	angle=fmod(i,2)*180 
	scanarc="projections:scanarc="+str(angle)+" "+str(angle+180)
	# call the reconstruction
	call([muhrec, "-f", cfgpath, firstindex, lastindex, matrixname, scanarc])
\end{verbatim}

This script assumes that you have a well configured Recon.xml file and that the data is acquired as a long sequence, e.g. a time series of CTs.
