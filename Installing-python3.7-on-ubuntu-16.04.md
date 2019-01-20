on my ubuntu 16.04 machine with only python 3.5 previously installed, i ran a script and it successfully compiled and installed python 3.7. i should note that the command to use it once installe on that machine is not "python3" but rather "python3.7" and also "pip3.7".  

step1
put the script below into a file called install-python.sh

step 2: 
at the command line run:
`sudo bash ./install-python.sh`
(the compilation took like 10 minutes on my ancient core2 quad processor.)
```
#Python 3.7.2 installer script for ubuntu 16.04
# Install requirements
sudo apt-get install -y build-essential
sudo apt-get install -y checkinstall
sudo apt-get install -y libreadline-gplv2-dev
sudo apt-get install -y libncursesw5-dev
sudo apt-get install -y libssl-dev
sudo apt-get install -y libsqlite3-dev
sudo apt-get install -y tk-dev
sudo apt-get install -y libgdbm-dev
sudo apt-get install -y libc6-dev
sudo apt-get install -y libbz2-dev
sudo apt-get install -y zlib1g-dev
sudo apt-get install -y openssl
sudo apt-get install -y libffi-dev
sudo apt-get install -y python3-dev
sudo apt-get install -y python3-setuptools
sudo apt-get install -y wget

# Prepare to build
mkdir /tmp/Python37
cd /tmp/Python37

# Pull down Python 3.7, build, and install
wget https://www.python.org/ftp/python/3.7.2/Python-3.7.2.tar.xz
tar xvf Python-3.7.2.tar.xz
cd /tmp/Python37/Python-3.7.2
./configure
sudo make altinstall
```

step3 (after python is installed): 
`pip3.7 install pipenv --user`
