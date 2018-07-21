Flightloop functions are provided by the `XProcessing` object.

A flightloop function is stored in the `Processor` object. 

* `XProcessing.Processor(`_your function_`)` - creates a new Processor object
* `Processor.getElapsedTime()` - time since X-Plane started
* `Processor.getElapsedCycles()` - number of flightloop cycles since X-Plane started

The function has to have the following parameters:

`function `_yourfunction_`(elapsedSinceLastCall, elapsedSinceLastFlightloop, counter)`

The function has to return a number stating when it wants to be called again:

* A positive number states in how many _seconds_ you want to be called again
* A negative number states in how many _cycles_ you want to be called again
* Returning 0 means you won't be called again

# Example

    function callback(elapsedSinceLastCall, elapsedSinceLastFlightloop, counter) {
    
    do your stuff here
    
    }
    
    var processor = new XProcessing.Processor(callback);