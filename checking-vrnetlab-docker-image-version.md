```
docker inspect --format='{{index .RepoDigests 0}}' registry.srlinux.dev/pub/vr-sros:20.10.R3
```

sha has is visible in harbor and that can uniquely identify the version of the image