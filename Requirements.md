Use your package manager or go to cpan and get the Tk800.xxx and Tk-Month modules.
Install the perl TK800.xxx and Tk-Month modules using your linux distro's package manager.
Or by hand as follows from inside the directory where you downloaded the modules:
gunzip Tk800.xxx.tar.gz   #where xxx is the minor nuber
tar -xvf ./Tk800.xxx.tar  #substitute Tk-Month for the Tk-Month module
cd ./Tk800.xxx	          #you may need to be root to install perl modules
perl Makefile.PL


Run Audio Transcriber/Recorder by running, from an xterm, recorder.pl from the directory where transcriber was unpacked. bash# /path-to-transcriber/recorder.pl
