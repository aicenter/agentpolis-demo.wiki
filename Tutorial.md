    git clone git@github.com:aicenter/agentpolis-demo.git
    cd agentpolis-demo
    virtualenv --no-site-packages ademo_virtenv
    source ademo_virtenv/bin/activate
    pip install roadmaptools 

    wget https://s3.amazonaws.com/metro-extracts.mapzen.com/hanoi_vietnam.osm.bz2 -O map.osm.bz2`
    bzip2 -d map.osm.bz2`

