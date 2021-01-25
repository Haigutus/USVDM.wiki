There is need to define realistic capability of a machine to provide Voltage control in a system.

* Simple Solution - Define Machine limits - a box of minP, maxP, minQ, maxQ
* Good Solution - Define Reactive Capability Curve - a polygon of multiple X and Y points



When Reactive Capability curve is defined it will have priority over Machine Limits, but one has to mind other logical restrictions:

1. Reactive Capability Curve can't have points outside Machine Limits area
2. Reactive Capability Curve can't have points outside Rated S circle



Once you have validated that the configuration of your equipment is good, one also has to validate if the set-point and solution are good

1. Set-point must to be within the Reactive Capability Curve or if not defined inside Machine limits
2. Solution should be close to Set-point and within the Reactive Capability Curve or if not defined inside Machine limits*

_*This is soft constraint, depending on the PF settings, but if relaxed PF settings are used to achieve a solution, then it just shows the quality of input data, but because models are quite dependent on neighboring models/grids, it may not mean that the data for given model is bad, just the assumptions on boundaries might be wrong and the model is ok once merged with up to date models neighboring models._

### Example

* Code: https://github.com/Haigutus/USVDM/blob/master/Tools/RDF_PARSER/examples/machines_out_of_bounds.py
* Discussion: https://github.com/Haigutus/USVDM/issues/9

![image](https://user-images.githubusercontent.com/11408965/105772273-9e2f3c80-5f6a-11eb-8867-b454b02ba671.png)
```
INFO - Loading CGMES_v2.4.15_RealGridTestConfiguration_EQ_V2.xml
INFO - Loading CGMES_v2.4.15_RealGridTestConfiguration_SSH_V2.xml
INFO - Loading CGMES_v2.4.15_RealGridTestConfiguration_SV_V2.xml
INFO - Loading CGMES_v2.4.15_RealGridTestConfiguration_TP_V2.xml
Parsing of filename failed
WARNING - No data available for CurveData
WARNING - 386/1347 Machines SV PF outside their limits or curve
WARNING - 361/1347 Machines SSH setpoint outside their limits or curve
WARNING - 546/1347 Machines SV PF Q outside their limits or curve
WARNING - 451/1347 Machines SSH Q setpoint outside their limits or curve
```

### Known issues
* Only one CIM curve type is supported at the moment


