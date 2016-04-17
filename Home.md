# Setting up Pyxform to convert .xlsx to .xml locally on a virgin Ubuntu machine

You need java.  Check if you have it:

    java -version

If you don't see something (most likely along the lines of java version "1.8.0_77"), then install java:

    sudo apt-get install -y openjdk-7-jdk

Now install a bunch of Python utilities needed for Pyxform to read Excel-style spreadsheet formats and deal with Unicode (I'm assuming you have Python; if not, install it). 

    sudo apt-get install -y python-unicodecsv
    sudo apt-get install -y python-setuptools
    sudo easy_install pip
    sudo pip install xlrd

Now install Git and clone the repo.  For the moment I'm using my fork in which I've fixed a small bug in the code (I've submitted a pull request to get the upstream fixed).  Normally you'd use the upstream version, not my temporary fork.  

    sudo apt-get install -y git
    git clone https://github.com/ivangayton/pyxform.git

Now step into the directory of the newly cloned repo on your machine, and you can call the xls2xform.py utility directly from your command line.

    cd pyxform
    python pyxform/xls2xform.py [inputfile] [outputfile]

Enjoy!


