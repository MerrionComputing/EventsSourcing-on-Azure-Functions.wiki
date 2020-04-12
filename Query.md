# Query

The Query class is part of the [[CQRS Support]] in this event sourcing library.  It allows for the creation of a special [[event stream]] backed entity which represents a query which is then used to implement and track the progress of that query.  

## Events

The events in the execution history of a query are:-
* **Query Created** - A new query has been created 
* **Parameter Value Set** - A parameter to be used when executing the query has been set
* **Output Location Set** - A destination to return the results to was added
* **Query Processing Requested** - The query is ready for the actual work to be performed
* **Query Completed** - A multi-step ([[event stream]] backed) query has completed

In addition the query can request the execution of [[projection]] or [[classification]] and the events for this will be added to the query's underlying [[event stream]]

## Projections

The built-in projections for a query are:-