## Install C, Clang

```
sudo apt-get update
sudo apt-get -y install build-essential
sudo apt-get -y install clang-3.5 llvm
sudo ln -s /usr/bin/clang-3.5 /usr/bin/clang; sudo ln -s /usr/bin/clang++-3.5 /usr/bin/clang++
sudo apt-get -y install libffi-dev libssl-dev libxml2-dev libxslt1-dev libjpeg8-dev zlib1g-dev
```

## Install Python, pip

```
sudo apt-get -y install python-pip python-dev
```

## Install Git

```
sudo apt-get -y install git
```

## Install VW

```
sudo apt-get -y install libboost-all-dev
git clone https://github.com/JohnLangford/vowpal_wabbit.git && cd vowpal_wabbit
make && sudo make install
cd cluster && sudo make install && cd ../..
```

## Install VP

```
git clone https://github.com/peterhurford/vowpal_platypus.git && cd vowpal_platypus && git checkout 1.0.2
sudo python setup.py install && cd ..
pip install retrying
```