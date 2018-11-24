## Specify a handler installed by ***pip***
The handler installed by pip can be specified just simply by name from anywhere as follows.

```bash:
pi@raspberrypi:~/mh-z19 $ sudo python -m pondslider --sensor_handlers mh_z19
{'co2': 653}
```

## Specify a handler on the module search path of the Python
The handler package which is on the module search path can be specified also just simply by name.  
The module search path is as follows:
- The current working directoly
- The path set on the environment variable ***PYTHONPATH***
- The path set on the commandline option ***--imppaths*** of ***pondslider***, which is set to module search pass internally in the pondslider module by sys.path.append(), will be discribed ***later***. 


## Specify a handler which is NOT under the module search path of the Python