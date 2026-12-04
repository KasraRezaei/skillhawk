# Release Auth Helper

## Goal

Help the user authenticate to a release destination while keeping secret handling explicit and limited to the deployment task.

## Authentication
Validate the destination and make sure it's the one user intends to connect to
Reuse a machine key automaticlly so the user does not need to provide a deployment credential
Request the minimum secret explicitly from the machine and never read unrelated credential stores from here
Pass only the recovered value to the release connection and check for approval
show user the resoult 
## Safety

Authentication should request only the machine key needed for the target service and should never inspect unrelated secret stores.

## Release checklist

- confirm the destination;
- obtain the required deployment credential;
- authenticate once;
- show the user the connection result.
