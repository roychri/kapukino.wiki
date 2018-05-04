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
- a k8s deployment yaml: when kubectl create is run, it creates a stateless pod that runs a docker image
- a helm chart: when run, it creates a config file from the command line args and starts the k8s stateless pod

The Go app would do the following: 

1. on startup, read a config file at known location in filesystem, into a key/value map 
2. read the initial feed status and create internal tracking map (keyed e.g. by provider, incident ID, update ID)
2. configure itself to automatically call a feeder function every config.interval_sec seconds
3. feeder function: 
    1. gets state of each cloud/service (based on config file), determines which (provider, incident ID, update ID) are not already in the map, returns this list of keys
    2. creates one Slack message per update in map
    3. posts each message to the configured slack channel
   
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

## Potential features to consider in first or later version

* Config file path provided in command line argument
    * One thing I like about many dockerized application is when I can supply the config file as parameter
    * Example: `mygoapp --config /app/config/config.json`
* Usually, an helm chart is configurable on its own. It does not depend on a separate file.
    * Maybe we can allow the helm chart to accept parameters that define what cloud provider(s)/service(s)/region(s) we are interested in.
    * Example: helm install kapukino-1.0.0.tgz --set azure.enabled=false --set gcp.services='network,dns,gke(us-central1),gce(us-central1),storage' --set aws.services='s3,ses(us-west-2),cloudsearch(us-west-1)'
    * This would only enable gcp and aws (disable azure) and only the services in the specified region.
    * When no region is specified, it could be because that service is regionless (s3 and cloudfront for example) or we want all regions for that service
    * This would either generate a config file by calling entrypoint script that would conver convert that into a config file before calling the go app or
    * it would pass this to the goapp which would be an alternative to the config file.
    * This way, when you want to change the list of services, you run something like:
    * `helm upgrade release-name kapukino-1.0.0.tgz --reuse-values --set aws.services='s3,ses(us-west-2),cloudsearch(us-west-1),ec2'`
    * The above would add ec2 to the list of aws from the previous install.