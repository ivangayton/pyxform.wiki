# Setting up Pyxform to convert .xlsx to .xml locally on a virgin Ubuntu machine

    sudo apt-get install -y openjdk-7-jdk
    sudo apt-get install -y python-unicodecsv
    sudo apt-get install -y python-setuptools
    sudo easy_install pip
    sudo pip install xlrd
    sudo apt-get install -y git
    git clone https://github.com/ivangayton/pyxform.git
    cd pyxform
    python pyxform/xls2xform.py [inputfile] [outputfile]


