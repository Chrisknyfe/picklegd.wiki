Welcome to the PickleMP wiki!

PickleMP is an addon for serializing arbitrary data sturctures, including custom classes, over the network and to disk. It is meant to be a replacement for var_to_str and var_to_bytes that fully supports custom classes, allowing you to register custom class picklers.

PicklerRegistry: a collection of Picklers that can serialize and deserialize.
* register(class, pickler)
* var_to_str
* str_to_var
* var_to_bytes
* bytes_to_var


Pickler: a resource that knows how to pickle the object being given to it. Is not tied to a specific class by default, you need to register it with a class to create that association.