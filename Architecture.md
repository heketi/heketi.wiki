# Overview

![arc](https://github.com/heketi/heketi/wiki/images/arch.jpg)

# Framework
Heketi uses simple HTTP framework from [Negroni](https://github.com/codegangsta/negroni) which is based on Go's HTTP library.  By using this framework, it allows developers to easily create and install features as middleware.

# Middleware
Middleware can be created and installed in Heketi using the Negroni HTTP framework.  Middleware sits in the HTTP pipeline allowing for possible software to enhance Heketi by inspecting HTTP requests.  All middleware in Heketi is available in the [middleware directory](https://github.com/heketi/heketi/tree/master/middleware).

# GlusterFS Framework Application

## Endpoint Handlers

## DB Models

### Cluster

### Node

### Device

### Volume

#### Creating a volume

# Executors

## Mock Executor

## SSH Executor

# Allocators

## Mock Allocator

## Simple Allocator