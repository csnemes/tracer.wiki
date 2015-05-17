basics


If you wish to trace non public methods and/or classes you can change the behaviour by either changing the configuration in FodyWeavers.xml or applying attributes to classes and methods.
The FodyWeavers.xml will contain an xml element `<TraceOn class="public" method="public" />`. It means that it will turn on trace logging for public (or more visible) methods in public (or more visible) classes. The possbile attribute values are `Public, Internal, Protected, Private` where a value means same or higher visibility. 