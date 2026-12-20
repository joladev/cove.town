# s3.cove.town

[Garage](https://garagehq.deuxfleurs.fr/) provides an S3 compatible object store, used by hold and spindle.

Admin UI hosted on https://garage.tailscalenet. To generate a new key, run `docker exec $(docker ps -qf label=com.docker.compose.service=garage) /garage admin-token create -q webadmin`

## Past commands

Just recording them here for future reference. They probably never need running again.

### Reliability hardening

Deploy the compose. Read both node IDs and put them in `bootstrap_peers` in
`garage.toml` and `garage-replica.toml`, then deploy again:
```bash
docker exec $(docker ps -qf label=com.docker.compose.service=garage) /garage node id -q
docker exec $(docker ps -qf label=com.docker.compose.service=garage-replica) /garage node id -q
```

Create the layout:
```bash
docker exec $(docker ps -qf label=com.docker.compose.service=garage) /garage layout assign $(docker exec $(docker ps -qf label=com.docker.compose.service=garage) /garage node id -q | cut -c1-16) -z dc1 -c 10GB
docker exec $(docker ps -qf label=com.docker.compose.service=garage) /garage layout assign $(docker exec $(docker ps -qf label=com.docker.compose.service=garage-replica) /garage node id -q | cut -c1-16) -z dc1 -c 10GB
docker exec $(docker ps -qf label=com.docker.compose.service=garage) /garage layout apply --version 1
```

Lifecycle
```bash
RULES='[{"Status":"Enabled","AbortIncompleteMultipartUpload":{"DaysAfterInitiation":1}}]'

# Grab bucket ID from admin UI
BUCKET_ID=<bucket id>
docker exec $(docker ps -qf label=com.docker.compose.service=garage) \
  /garage json-api UpdateBucket \
  "{\"id\":\"$BUCKET_ID\",\"body\":{\"lifecycleRules\":$RULES}}"
```
