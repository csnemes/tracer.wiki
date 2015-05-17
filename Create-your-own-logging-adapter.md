Creating your own custom tracer adapter is pretty easy. I'll walk you through the steps of creating one.

###Step 1
Create a project for it. Add reference to your preferred logging framework. There is NO need to reference Tracer (or Fody, or Cecil) at all. It mostly works on conventions and a bit of a configuration.

###Step 2
Add a public class that will serve as the logger adapter. The only requirement here is that it must contain some public instance methods for the trace logging.
Namely it must have a method with `public void TraceEnter(string methodInfo, string[] paramNames, object[] paramValues)` signature and another one with `public void TraceLeave(string methodInfo, long numberOfTicks, string[] paramNames, object[] paramValues)`. These will be called runtime for each method entry and exit. Let's look at them in details.

**TraceEnter** will receive a string containing the method name and two arrays. One with the name of the arguments and one with the values. If paramNames might be null meaning no argument at all. The list of arguments will also contain any byRef and will not contain any out argument.  It's up to you to convert them into whatever format you want and send it to the actual log.

Tracer.Log4Net does something similar:

        public void TraceEnter(string methodInfo, string[] paramNames, object[] paramValues)
        {
            if (_logger.IsEnabledFor(Level.Trace))
            {
                if (paramNames != null)
                {
                    var parameters = new StringBuilder();
                    for (int i = 0; i < paramNames.Length; i++)
                    {
                        parameters.AppendFormat("{0}={1}", paramNames[i], paramValues[i] ?? NullString);
                        if (i < paramNames.Length - 1) parameters.Append(", ");
                    }
                    Log(Level.Trace, methodInfo, String.Format("Entered into ({0}).", parameters));
                }
                else
                {
                    Log(Level.Trace, methodInfo, "Entered into.");
                }
            }
        }

 


