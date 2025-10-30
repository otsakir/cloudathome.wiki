## homes

Homes endpoint manages home accounts. As a bare minimum, a home consists of a **name** (compatible with POSIX username syntax) an **index** and an ssh **public key**. _name_ and _public_key_ are given by the user. _index_ is determined by the available home slots in the system and is assigned automatically.

### New home
```
POST /api/homes/
{"name":"alice", "public_key":"sshpublickeytext"}

Response
{"index":0, "ssh_username": "home01_alice"}
```

### Update public key
```
PATCH /api/homes/1
{"public_key":"newpublickey"}

Response 200 OK
{"index":1, "ssh_username": "home01_alice", "public_key":"newpublickey"}
```

### TBD

```
GET /api/homes/0

Response
{"index":0, "ssh_username": "home01_alice"}

```

## tunnel mappings

Tunnel mappings represent traffic forwarding from a domain name to a listening end of the tunnel residing inside the cloudserver. A set of subsequent

## /api/proxy-mappings/

[TBD]

## /api/proxy/instance/

PUT - reload settings  
DELETE - stop instance if possible  
GET - get one-liner status  

