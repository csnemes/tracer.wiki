## Basics of using Tracer
Once you added some of the tracer logger adapters to your project it will do the weaving on every build using Fody. It will add trace enter and leave logs and it will rewrite static log calls.

###Trace enter and leave 
Trace enter and leave are trace level log calls at the beginning and at the end of the method. Enter logs the location (class name, method name) and all arguments. Trace leave will log the return value (if any) and the time spent in the method. Both enter and leave handle ByRef and Out arguments properly. If an exception is thrown within the method leave won't be logged.

The default configuration will trace public methods of public classes. If you wish to trace non public methods and/or classes you can change the behaviour by either changing the configuration in FodyWeavers.xml or applying attributes to classes and methods. 
The FodyWeavers.xml will contain an xml element `<TraceOn class="public" method="public" />`. It means that it will turn on trace logging for public (or more visible) methods in public (or more visible) classes. The possbile attribute values are `Public, Internal, Protected, Private` where a value means same or higher visibility. 

An other way to influence trace logging is to use the trace attributes. We have two of them:
+ TraceOn
+ NoTrace

If you put `[NoTrace]` on a method that method will not be traced. If you put it on a class none of its methods will be traced.

    [NoTrace]
    public void DontTraceMe()
    { ... }

If the TraceOn attribute is put on a method it means that the method should be traced.


You might wonder what happens if for a given method there are multiple trace configurations are specified. Tracer processes them taking into account the hierarchy. So an attribute on a method always overrides attributes on classes or the global config in FodyWeavers.xml. Class attribute will override the global config. For nested classes the attribute on an inner class overrides the attribute on the outer class.
Take this example:

    [TraceOn(TraceTarget.Private)]
    public class LogAllPrivateMethods
    {

        [NoTrace]
        private void VeryFrequentlyCalledUnitrestingMethod()
        { }
    }

The global is set to public/public so `TraceOn` overrides to have all methods traced. But we don't want to trace that `VeryFrequentlyCalledUnitrestingMethod` method so we use `[NoTrace]`.