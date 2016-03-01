TestFlightFailure
=================

Properties
----------
None on the base module

Description
-----------
TestFlightFailure is the base module for every failure in TestFlight.  The base module by itself does nothing.

**It is normal to have multiple TestFlightFailure modules on a part, one for each failure mode, but you should never have more than one of a specific type**

Derived Modules
---------------
**TestFlightFailure_Explode** Generic failure for any part, goes boom

**TestFlightFailure_IgnitionFail** For engines, when turning on, chance to turn off
* restoreIgnitionCharge = false //using RealFuels? set true to not waste charge
* ignorePressureOnPad = true //ignore ignition failing related to Q if on pad

**TestFlightFailure_LockGimbal**
**TestFlightFailure_ReducedMaxThrust**
**TestFlightFailure_ResourceLeak**
**TestFlightFailure_ShutdownEngine**

