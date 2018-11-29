_Section in progress_

# Modifying the source code for logging new values

To do so, one should include an entry of the buildLog function at the appropriate location in the code.
For instance, if one wants to record once the initial color of the tracking cursor, one should include the following in the onStart section of the track.py file : self.buildLog(["STATE", "TARGET", "COLOR", self.parameters['cursorcolor']]).
One should note however that this kind of manipulation requires minimal knowledge about python programming syntax and especially about how to interact with functions and dictionaries.