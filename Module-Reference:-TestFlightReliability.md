TestFlightReliability
===================

Properties
----------
* `configuration`

Description
-----------
The TestFlightReliability module is responsible for determining both the Base Failure Rate and Momentary Failure Rates of a part.  Different versions of this module do different things.  The base version of this module is also responsible for determining *general failure* and triggering random failures when appropriate.  Derived modules may implement custom Momentary Failure Modifiers, or even trigger their own custom failures, but they should never always leave the handling of general failures to the base module.

**There must always be a base TestFlightReliability module on a part, but there can be an additional number of secondary Reliability derived modules as well**

Derived Modules
---------------
**TestFlightReliability_EngineCycle**
* ratedBurnTime how long engine is intended to last

**TestFlightReliability_DynamicPressure** Dynamic pressure
* reliabilityAtPressure curve, 1.0 is normal, higher fails more

**TestFlightReliability_SkinTemperature** Part skin temperature
* temperatureCurve 1.0 is normal, higher fails more

**TestFlightReliability_InternalTemperature** Part internal temperature
* temperatureCurve 1.0 is normal, higher fails more