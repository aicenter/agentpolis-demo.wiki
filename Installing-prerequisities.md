We will work with [pip](https://pypi.python.org/pypi/pip), [wget](https://www.gnu.org/software/wget/), [maven](https://maven.apache.org/) and [virtualenv](https://virtualenv.pypa.io/en/stable/)(optional). You can follow steps below to install and run it properly.Welcome to the agentpolis-demo wiki!


### Installing

Use

```
python get-pip.py
```

for installing pip, 

```
sudo apt-get install maven
```

for installing maven and

```
sudo pip install virtualenv
```

for virtualenv or eventually on Windows use


```
pip install virtualenv
```

If you are running in Linux, type


```
mkdir ~/virtualEnvironment && cd ~/virtualEnvironment
```

then clone this GitHub project

```
git clone https://github.com/aicenter/agentpolis-demo.git
```
or clone with ssh
```
git clone git@github.com:aicenter/agentpolis-demo.git
```

and finally use

```
virtualenv --python path/to/python2.7/interpreter --no-site-packages --distribute .env && source .env/bin/activate
```

where you subtitute path/to/python2.7/interpreter with your own path to python 2.7 interpreter to create isolated Python environment.