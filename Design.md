Welcome to the kapukino wiki!

Objective: create an app that can easily be installed in your k8s cluster, to monitor any/all of the big 3 cloud providers. The app only posts cloud status updates, not absolute (aggregated) status.

Concepts: 

- be notified of when things are resolved so you know to turn back on the services that had to be turned off due to the incident. Example: with a network outage in GCP, had to disable a few features on the client site to reduce errors and timeouts. When the incident was resolved, those features were manually re-enabled.
- do not want the same message to be posted on Slack again since likely will setup that channel to notify (SMS, email, etc) about new messages; do not want to get a notification for something already notified about else could end up spending time trying to figure out if its something new or not. 

## Overview

We're envisaging the following architectural components: 

- a configuration file (optional)
- a Go app: it can be run from command line, and will read the config file if there is one (to override defaults)
- a docker image: when run, it runs the Go app such that it looks for config file in /usr/lib/ourapp
- a k8s yaml: when kubectl create is run, it creates a stateless pod that runs a docker image
- a helm chart: when run, it creates a config file from the command line args and starts the k8s stateless pod

The Go app would do the following: 

1. on startup, read a config file at known location in filesystem, into a key/value map 
2. read the initial feed status and create internal tracking map (keyed e.g. by provider, incident ID, update ID)
2. configure itself to automatically call a feeder function every config.interval_sec seconds
3. feeder function: 
   a) gets state of each cloud/service (based on config file), determines which (provider, incident ID, update ID) are not already in the map, returns this list of keys
   b) creates one Slack message per update in map
   c) posts each message to the configured slack channel
   
Errors can occur for every one of those steps. The Go app should log to stderr for errors, and to standard out for everything else. K8s automatically captures such output. In GCP it is available in StackDriver, for instance. 

## Strategy

Create a Go app that has the above design but with hardcoded returns / side effects from its feeder sub-fDunctions:

0. Define a preliminary format for the config file
1. it reads config file into map (so we can test from helm/k8s/docker/command line); 
2. stub that reads feed: gets a feed from GCP (simplest of all providers), but doesn't use it, returns hardcoded status mapping (without using feed, for now);
3. stub that converts new updates to list messages;
4. stub that posts messages to Slack (uses hardcoded slack channel etc). 

Once we have tested the above in our local Go devenv, 

1. We create Docker image, k8s yaml, and helm chart. 
2. Once all kinks ironed out, we go back to the Go app source and properly implement the feeder sub-functions. 

