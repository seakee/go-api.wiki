# go-api.sh Usage Documentation

This document explains how to use the provided shell script (`scripts/go-api.sh`) to manage building, running, and deploying the `go-api` application.

## Environment Variables

- `APP_NAME`: The name of the application. Default is `go-api`.
- `IMAGE_NAME`: The name of the Docker image. Default is `$(APP_NAME):latest`.
- `CONFIG_DIR`: The directory for configuration files. Default is `$(pwd)/bin/configs`.
- `TZ`: The timezone for the Docker container. Default is `Asia/Shanghai`.
- `RUN_ENV`: The environment in which the application will run. Default is `local`.

## Functions

### `all`

The default target that includes formatting, linting, testing, and building the application.

```sh
./scripts/go-api.sh all
```

### `fmt`

Formats the source code using `gofmt` and organizes imports using `goimports`.

```sh
./scripts/go-api.sh fmt
```

### `build`

Formats the source code and builds the Go binary.

```sh
./scripts/go-api.sh build
```

### `run`

Runs the application binary.

```sh
./scripts/go-api.sh run
```

### `docker-build`

Builds the Docker image for the application.

```sh
./scripts/go-api.sh docker-build
```

### `docker-run`

Stops and removes any existing Docker container with the same name, then runs a new Docker container for the application.

```sh
./scripts/go-api.sh docker-run
```

### `docker-clean`

Stops and removes any existing Docker container with the same name.

```sh
./scripts/go-api.sh docker-clean
```

### `clean`

Cleans up build artifacts.

```sh
./scripts/go-api.sh clean
```

## Example Usage

### Default Usage

1. **Format the source code:**

   ```sh
   ./scripts/go-api.sh fmt
   ```

2. **Build the application:**

   ```sh
   ./scripts/go-api.sh build
   ```

3. **Run the application:**

   ```sh
   ./scripts/go-api.sh run
   ```

4. **Build the Docker image:**

   ```sh
   ./scripts/go-api.sh docker-build
   ```

5. **Run the Docker container:**

   ```sh
   ./scripts/go-api.sh docker-run
   ```

6. **Clean up build artifacts:**

   ```sh
   ./scripts/go-api.sh clean
   ```

### Using Custom Parameters

You can override the default variables by setting them before invoking the script. Here are some examples:

1. **Change the application name:**

   ```sh
   APP_NAME=myapp ./scripts/go-api.sh build
   ```

2. **Set a different timezone for the Docker container:**

   ```sh
   TZ=America/New_York ./scripts/go-api.sh docker-build
   ```

3. **Specify a custom Docker image name:**

   ```sh
   IMAGE_NAME=myapp:1.0.0 ./scripts/go-api.sh docker-build
   ```

4. **Change the configuration directory:**

   ```sh
   CONFIG_DIR=/path/to/configs ./scripts/go-api.sh docker-run
   ```

5. **Set a different run environment:**

   ```sh
   RUN_ENV=production ./scripts/go-api.sh docker-run
   ```

## Notes

- Ensure that Docker is installed and running on your system before using the Docker-related functions.
- Customize the environment variables in the `build.sh` script as needed for your specific environment and requirements.