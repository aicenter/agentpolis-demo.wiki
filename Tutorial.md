### Prerequisities
We will work with [pip](https://pypi.python.org/pypi/pip), [wget](https://www.gnu.org/software/wget/), [maven](https://maven.apache.org/) and [virtualenv](https://virtualenv.pypa.io/en/stable/)  (optional). 
On Ubuntu Linux, those can be installed through e.g. through package manager:

    sudo apt-get install maven python-pip python-virtualenv

### Downloading source code

Clone this repository to your local machine: 

    git clone git@github.com:aicenter/agentpolis-demo.git

The source code will be in directory called `agentpolis-demo`. The subsequent commands must be executed in this directory:

    cd agentpolis-demo

### Preparing python virtual environment

Virtualenv is a tool that allows to create Python environments that are isolated from the rest of the system. 
We will need to install several third party libraries, it is a good idea to do it in an isolated environment to avoid possible incompatibilities with the packages already installed in the system. To create a new virtual environment, whose configuration will bein ademo_virtenv directory run:   

    virtualenv --no-site-packages ademo_virtenv

Then, activate the virtual environment, run: 

    source ademo_virtenv/bin/activate

And install all the required dependencies in the virtual environment using pip: 

    pip install -r requirements.txt 

### Downloading OSM map data

To prepare a simulation of a particular urban area, we first need to download OSM data for that area. One way is to use one of 200 [Metro Extracts](https://mapzen.com/data/metro-extracts/) offered by [Mapzen](https://mapzen.com/) company. One of the smallest is the extract of Hanoi, Vietnam. The OSM data for Hanoi can be downloaded in compressed OSM XML format through this link:        

    wget https://s3.amazonaws.com/metro-extracts.mapzen.com/hanoi_vietnam.osm.bz2 -O map.osm.bz2

We will need to decompress the file to obtain the XML data:

    bzip2 -d map.osm.bz2`

### Processing OSM data
Next, we will need to process the OSM data to obtain a collection of geoJSON files that as a specification of roadnetwork in Agentpolis. The steps needed to obtain geoJSON input files for AgentPolis from OSM data file are implemented in in `process_map.py` script. The following command will use OSM data from `map.osm` file to create geoJSON input files in `data` directory:

      python process_map.py map.osm data

Finally, we prepared a simple urban traffic scenario that will be executed in the given road network. The scenario is implemented in Java and can be compileed through Maven:

      mvn compile

A single simulation run can be executed using Maven as 
     
      mvn exec:java -Dexec.mainClass="cz.cvut.fel.aic.agentpolis.demo.OnDemandVehiclesSimulation"
 



 