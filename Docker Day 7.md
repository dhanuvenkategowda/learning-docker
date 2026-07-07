# Docker Day 7: Docker Networking

## Bridge Network
A default network driver that creates an isolated network on the host; containers on the same bridge network can communicate with each other using IP addresses or container names via embedded DNS.



## Host Network
Container shares the network namespace with the host, allowing direct access to the host's network interfaces and ports without network translation; provides maximum performance but reduces isolation.

### Commands:
```bash
# Run container on host network
docker run -d --network host --name myapp nginx

# View container with host network
docker inspect myapp | grep -i network
```

## Custom Networks
User-defined networks that offer enhanced isolation, automatic DNS resolution, and flexible container connectivity; supports bridge, overlay, and macvlan driver types for various deployment scenarios.

### Commands:
```bash
# Create custom bridge network
docker network create --driver bridge custom-net

# Connect container to custom network
docker network connect custom-net container-name

# Disconnect container from custom network
docker network disconnect custom-net container-name
```

## Container-to-Container Communication
Enables direct communication between containers on the same network using container names as hostnames; Docker's embedded DNS server resolves container names to IP addresses automatically within the network.


## Common Networking Operations
```bash
# List all networks
docker network ls

# Inspect a network
docker network inspect bridge

# View container IP address
docker inspect container-name | grep -iA ipaddress

# Test container-to-container connectivity
docker exec -it container-name ping other-container-ip

# Remove a network
docker network rm network-name
```
