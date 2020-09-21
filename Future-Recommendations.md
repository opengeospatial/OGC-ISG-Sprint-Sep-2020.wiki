
## Cognitics Suggestions

### Temporal Attribution

Temporal attribution would allow queries by time of interest in addition to bounding box.

Our suggestion for this is to add three timestamps to the GeoVolumes containers:
1. Time: the time the container was added to the collection
2. Start: the time the container becomes valid
3. Stale: the time the container expires

We would expect these to be optional features.

(Jerome pointed out that this may be covered in oapi_common: https://github.com/opengeospatial/oapi_common/blob/master/collections/requirements/collections/REQ_rc-time-response.adoc)
