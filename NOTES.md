## Testing the Renovate Bot Configuration

```bash
podman run --rm -v .:/workdir:ro --workdir /workdir -e LOG_LEVEL=DEBUG docker.io/renovate/renovate --platform local
```
Replace `podman` with `docker` if you are using Docker instead of Podman.
