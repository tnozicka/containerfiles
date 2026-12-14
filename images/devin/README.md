# Devin

## Usage
```
podman run -it --rm -v="${HOME}/devin:/home/devin:Z" -v="`pwd`:/src:Z" quay.io/tnozicka/images:devin
```

### OpenClaw
```
podman run -it --rm -v="${HOME}/devin:/home/devin:Z" -v="`pwd`:/src:Z" --entrypoint=openclaw quay.io/tnozicka/images:devin
```
