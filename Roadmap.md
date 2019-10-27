# Roadmap

The idea is to get a basic framework out that can (a) get a good kicking in real world environments and (b) be used as a learning tool for developers seeking to understand event sourcing.

## First version 

The first version of the product is a library that uses Azure AppendBlob to implement the underlying streams and stores the [[events]] as JSON so that the data can be shared with other systems/languages (_and looked at in Notepad_).


## Current version 

Additional provider for persisting the event stream to Azure tables, with the selection of persistence type and connection string by environment strings for configuration from the Azure portal.

It also sends out [[notification]] messages when a new event stream is created or when a new event is appended to an existing event stream via **Azure Event Grid**.

## Future plans

This could be expanded to allow for a trigger binding such that an event written to an event stream can send a notification which can trigger off a new azure function (or many such) - thus allowing these to be used as the basis for an event driven architecture.

This trigger should be an Azure binding, and should allow for filtering by event type and/or instance identifier.

(_Feel free to add any desires by writing them up as a new issue_)