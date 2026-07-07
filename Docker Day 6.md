# Docker Day 6: Volumes & Bind Mounts

## Stateless Applications (No Memory Needed)
Stateless applications don't need to remember anything—they just process requests and move on. Use the `--rm` flag to delete containers automatically after they stop, since no data needs saving.

## Stateful Applications (Need Memory)
Stateful applications must remember data, like databases that store records. You need volumes to save data so it doesn't disappear when the container restarts.

## Named Volumes for Stateful Apps
Named volumes are the safe way to store data in production—Docker manages the storage automatically. Perfect for databases like MySQL that need reliable, protected data storage.

## Bind Mounts for Development
Bind mounts connect your computer's folders to the container, letting you edit code and see changes instantly. Great for both stateless and stateful apps during development work.
