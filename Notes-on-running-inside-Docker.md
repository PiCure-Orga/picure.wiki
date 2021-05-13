Docker containers can not access the GPIO interfaces nor the I2C bus of their host system.
Therefore the docker container has to be run with two special commands.

### I2C
```bash
--device /dev/i2c-1
```

### GPIO
```bash
--device /dev/gpiomem
```

## Startup command
```bash
docker run -p 80:5000 --device /dev/i2c-1 --device /dev/gpiomem -v picure:latest
```

This will also expose the web service running at port 5000 inside the container on the host system's port 80 (default http port).