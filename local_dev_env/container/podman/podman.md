# PODMAN

## Requirements

## Installation


## Setup


## Usage

## Misc
- List
```bash
# Images
podman image --all
podman image ls

# Containers
podman ps

## Include container sizes
podman ps -as

podman ps -a -f status=exited

```

- Delete
```bash

podman rm <container_name_or_id>
# Remove running container
podmnan rm -f <container_name_or_id>

# Delete all stopped containers at once
podman container prune

## Images

# Clear unused and dangling image cache
podman image prune -a

# Clear Build Cache specificially
podman build prune

# Wipe every image
podman rmi -f $(podman images -aq)




```

## References

