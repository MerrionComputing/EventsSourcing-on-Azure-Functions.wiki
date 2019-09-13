# Event Context

When an event is written to an [[event stream]], as well as the event data some context fields are added:

* **Event Type** - The business meaningful name of the type of event that was appended.  
* **Correlation Identifier** - A string that can be set to an identifier to link together events that were appended by the same _thing_ (Typically by a single command)
* **ContextSource** - Where the event came from - this could be the name of the command, or system for example.
* **Commentary** - Additional text that can be set to whatever the system would like - typically used for logging purposes

_These context fields are not available to a [[Projection]] as they are not meant to be used for business logic._