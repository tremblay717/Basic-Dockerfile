# Basic Docker File

Basic Docker File from [Roadmap.sh](https://roadmap.sh/projects/basic-dockerfile) projects.

The goal of this project was to create a simple Dockerfile using Alpine that prints a string before exiting.

This project was made on macOS.

---

## Prerequisites

Start by downloading and installing Docker on your system:

```zsh
brew install --cask docker
```

Start the Docker daemon by launching the Docker Desktop app.

Use this command to ensure it is running:

```zsh
docker info
```

---

## Project setup

Create a folder on your system and add a `Dockerfile` and a shell script called `script.sh`:

```zsh
mkdir my-docker-project
cd my-docker-project
touch Dockerfile script.sh
```

---

## Shell script

Add the following content to `script.sh`:

```sh
#!/bin/sh
echo "Hello, John Doe"
```

Make sure the file is saved.

---

## Dockerfile

Open the `Dockerfile` and add the following content:

```Dockerfile
FROM alpine:latest
COPY script.sh /script.sh
RUN chmod +x /script.sh
CMD ["sh", "/script.sh"]
```

---

## Explanation

The Dockerfile does the following:

- Downloads a lightweight Linux distribution called Alpine, which is used as the base image
- Copies the shell script into the container filesystem
- Executes the script, prints a message, and exits

## Building the image
Save the Dockerfile and run this command:
```zsh
docker build -t test:latest .
```
You can verify that your image is created with this command:
```
docker images
```
You should see an image called `test:latest` in the output.

## Running the image
The final step is to run this command :
```
docker run test:latest
```
Your terminal will print the following:

`Hello, John Doe instead of Hello, Captain!.`
