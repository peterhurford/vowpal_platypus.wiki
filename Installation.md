## Ubuntu

#### Install C, Clang, Pip

```
sudo apt-get update
sudo apt-get -y install build-essential clang-3.5 llvm
sudo ln -s /usr/bin/clang-3.5 /usr/bin/clang; sudo ln -s /usr/bin/clang++-3.5 /usr/bin/clang++
sudo apt-get -y install libffi-dev libssl-dev libxml2-dev libxslt1-dev libjpeg8-dev zlib1g-dev
```

#### Install VW

```
sudo apt-get -y install libboost-all-dev
git clone https://github.com/JohnLangford/vowpal_wabbit.git && cd vowpal_wabbit
make && sudo make install && cd ..
```

#### Install VP

```
sudo apt-get -y install python-pip
pip install git+https://github.com/peterhurford/vowpal_platypus.git@master
pip install retrying
pip install git+https://github.com/uqfoundation/dill.git@master
pip install git+https://github.com/uqfoundation/pathos.git@master
```


## Mac OSX

```
brew install coreutils
brew install pip
brew install vowpal-wabbit
pip install git+https://github.com/peterhurford/vowpal_platypus.git@master
pip install retrying
pip install git+https://github.com/uqfoundation/dill.git@master
pip install git+https://github.com/uqfoundation/pathos.git@master
```