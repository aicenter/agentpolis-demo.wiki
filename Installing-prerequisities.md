We will work with [pip](https://pypi.python.org/pypi/pip), [wget](https://www.gnu.org/software/wget/), [maven](https://maven.apache.org/) and [virtualenv](https://virtualenv.pypa.io/en/stable/)  (optional). 
You can follow steps below to install and configure those tools on Ubuntu Linux.


### Installing

First, we will need PIP - a popular package manager for Python. To install it, run: 

```
python get-pip.py
```

Maven is the most popular build tool for Java. In Ubuntu, it can be installed as 

```
sudo apt-get install maven
```

Virtualenv allows to create Python environments that are isolated from the rest of the system. We will need to install several third party libraries, it is a good idea to do it in an isolated environment to avoid possible incompatibilities with the packages already installed in the system. To install virtualenv, run 

```
sudo pip install virtualenv
```

Then, create a directory that will represent a virtual environment. 

```
mkdir ~/virtualEnvironment && cd ~/virtualEnvironment
```

We will clone the source code from this GitHub repository. Either through https

```
git clone https://github.com/aicenter/agentpolis-demo.git
```
or using ssh
```
git clone git@github.com:aicenter/agentpolis-demo.git
```
Now we need to install python's requirements.

```
pip install -r requirements.txt
```

Finally, we set-up the Python virtual environment.

```
virtualenv --python path/to/python2.7/interpreter --no-site-packages --distribute .env && source .env/bin/activate
```

where you subtitute path/to/python2.7/interpreter with the path to python 2.7 interpreter.

## Examples of usage

Go to folder python_scripts and type

map_downloader.py (optional)

```bash
    path/to/python2.7/interpreter map_downloader.py "Hanoi" # or another city (there are almost 200 cities all around the world)
```

preprocess_map.py

```bash
    path/to/python2.7/interpreter preprocess_map.py path/to/OSMfile.osm
```

go back to parent directory then clean, build and run visualisation

```bash
    mvn -X clean install exec:java -Dexec.mainClass="cz.cvut.fel.aic.agentpolis.demo.OnDemandVehiclesSimulation"
```
!FILES CREATED BY SCRIPTS ARE SAVED IN ROOT DIRECTORY OF PROJECT!