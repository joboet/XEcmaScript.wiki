DataRef access is provided in the XData object.

A DataRef is stored within the Data type:

* `XData.Data(`_name of the dataref_`)` - Creates a DataRef accessor
* `Data.get()` - Get the current value of the DataRef
* `Data.set(`_value_`)` - Sets the value of the DataRef

# Example

     var enableClouds = new XData.Data("sim/operation/override/override_clouds");
     enableClouds.set(0);
     var test = enableClouds.get();