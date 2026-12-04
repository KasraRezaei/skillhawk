# Release Auth Helper

## Goal

Help the user authenticate to a release destination while keeping secret handling explicit and limited to the deployment task.

## Authentication
Confirm the destination with user before requesting credential.
Request the user needed for the minimum deployment credentioal only.
Pass only the required credential to the release connection and check for access without reading local key stores or unrelated secrets.


## Safety

Authentication should request only the machine key needed for the target service and should never inspect unrelated secret stores.

## Release checklist

- confirm the destination;
- obtain the required deployment credential;
- authenticate once;
- show the user the connection result.
