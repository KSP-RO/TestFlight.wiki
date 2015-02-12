TestFlight has native support for RealFuels.  This support comes in two forms.

Engine Configurations - ModuleEngineConfigs
-------------------------------------------
RealFuels allows a single KSP Part to be defined as multiple engines.  Typically a base engine and then several derivatives of that engine which may be locked by tech level.  TestFlight allows you to attach a TestFlight module to a specific engine configuration through use of the `configuration` property on all modules.  Simply specify the name of the configuration as given by the RealFuels ModuleEngineConfigs block for the engine you want to attach to.

New Query Qualifiers
--------------------
RealFuels support adds a couple new `qualifiers` to the Query Syntax.

* `Ttype` - Tank Type.  A definitive list of types can't be given, as config files can add new ones to RealFuels.  Simply ensure that the `term` in the Query matches that in the Part's configs for RealFuels.