Ponylib use [fabric powered](https://github.com/fabric/fabric) command line tools. Them should be executed into virtualenv. But it has simple bash wrapper that do all work for you:

    cd ponylib
    ./vfab COMMAND1[:PARAM1,PARAM2...]


If you need you can do it manualy:
    
    cd ponylib
    . bin/activate
    fab COMMAND1[:PARAM1,PARAM2...]