# Event Sourcing on Azure Functions

## Introduction

This project demonstrates Event Sourcing as a persistence mechanism for Azure "Serverless" Functions.

Each entity in the system is backed by an event stream, being the complete ordered history of all the events that have occurred to that entity.  Functions which modify the state of an entity (commands) do so by appending one or more events onto the end of that event stream and functions which get state (queries) do so by running a projection over that event stream that evaluates the current state of the properties that it requires.

## How to use this library

### Updating an entity (Command functions)

### Getting the state of an entity (Query functions)

### Configuration

The connection string(s) to use to connect to the backing storage mechanism are read from the environment variables (and can therefore be set by the Azure portal for your functions application) or if not present there they can be read from your `.config` files.
_(NB: If they are stored in config files be careful not to add these to any public source control)_

## How it works

### Event streams overview

### Projections overview

### AppendBlob implementation

In this implementation each entity gets its own event stream in a blob where the path and filename reflect the combination of domain, entity type and unique entity instance identifier.  Events are stored in JSON and appended to the end of the blob.
