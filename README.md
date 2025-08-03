# Resaro Take-Home Task

## Running

### Build docker image

```bash
docker -t build app .
```

### Usage example

```bash
docker run -it \
  -v $(pwd)/assets:/app/assets:ro \
  -v $(pwd)/output:/app/output \
  app \
  task --source-image assets/person_1.jpg --object-image synthetic_cap_resized.jpg --output output
```
