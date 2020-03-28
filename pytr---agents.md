# Overview

**pytr** programs are connected to the [mind](TODO) of a software agent. The mind has a knowledge base - simply the set of attributes that it defines (or that are defined by pytr program). 

## Mind

The agent mind is written in Python, it is responsible for updating the knowledge-base based on incoming perceptions. For more details about agents and minds see [pystarworlds](https://github.com/dicelab-rhul/pystarworlds/wiki/Agent). Minds in pyteleor are special instances of minds in pystarworlds. They define the method `revise(self, **perceptions)` which should be used to update the agents beliefs based on any incoming sensory perceptions. `perceptions` is a dictionary that maps sensor ID's to the most recent perceptions.




## Files
In order to link a pytr program with a mind, they must share a name. The pytr program should be written in a file `MIND.pytr` where `MIND` is the name of the class that defines the agent mind. The `.pytr` file must be placed in the same director as the `.py` that defines the mind class. 

**Directory structure:**  
```
project    
 ├── mind.py  
 └── MyMind.pytr  
```
**Contents of `mind.py`:**
```
from pyteleor import Mind 
class MyMind(Mind):
   pass
```

**Contents of `MyMind.pytr`:**
```
x < y -> motor(turn(30)) 
->
```






