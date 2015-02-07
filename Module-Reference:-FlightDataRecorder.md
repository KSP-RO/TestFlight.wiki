FlightDataRecorder
===================

Properties
----------
* `configuration`
* `flightDataMultiplier`
* `flightDataEngineerModifier`

Description
-----------
FlightDataRecorder is responsible for adding flight data to a part.  Typically every frame the FlightDataRecorder calculates the amount of flight data gained and sends it to the TestFlightCore for recording.  The base version of this module records data at all times, but various other versions of this module restrict the recording of data to certain conditions.

**There can only ever be a single FlightDataRecorder module on a part**

Derived Modules
---------------
FlightDataRecorder_Resources    
FlightDataRecorder_Engine    
