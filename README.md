## Development

Assumes the host is macOS with Docker Desktop.

### 1. Download the Dockerfile and entrypoint

```sh
curl -L -O https://raw.githubusercontent.com/uraitakahito/hello-javascript/refs/tags/1.2.5/Dockerfile.dev
curl -L -O https://raw.githubusercontent.com/uraitakahito/hello-javascript/refs/tags/1.2.5/docker-entrypoint.sh
chmod 755 docker-entrypoint.sh
```

### 2. Build the image

```sh
PROJECT=$(basename `pwd`) && docker image build -f Dockerfile.dev -t $PROJECT-image . --build-arg TZ=Asia/Tokyo --build-arg user_id=`id -u` --build-arg group_id=`id -g`
```

### 3. (First time only) Create a volume for shell history

```sh
docker volume create $PROJECT-zsh-history
```

### 4. Start the container

`-p 4000:4000` publishes the Apollo Server port so the GraphQL endpoint is reachable from the host. The `ssh-auth.sock` mount is the Docker Desktop for Mac virtual socket used to forward the host ssh-agent.

```sh
docker container run -d --rm --init -p 4000:4000 -v /run/host-services/ssh-auth.sock:/run/host-services/ssh-auth.sock -e SSH_AUTH_SOCK=/run/host-services/ssh-auth.sock -e GH_TOKEN=$(gh auth token) --mount type=bind,src=`pwd`,dst=/app --mount type=volume,source=$PROJECT-zsh-history,target=/zsh-volume --name $PROJECT-container $PROJECT-image
```

### 5. Attach to the container via VS Code

1. Open **Command Palette** (Shift + Command + P)
2. Select **Dev Containers: Attach to Running Container**
3. Open the `/app` directory

See the [VS Code documentation](https://code.visualstudio.com/docs/devcontainers/attach-container#_attach-to-a-docker-container) for details.

### 6. (First time only) Fix history volume ownership

Inside the container:

```sh
sudo chown -R $(id -u):$(id -g) /zsh-volume
```

### 7. Install dependencies and start the server

Inside the container:

```sh
npm ci
npm run start
```

Open http://localhost:4000/ on the host to access the GraphQL endpoint.

See the Apollo Server [Getting Started guide](https://www.apollographql.com/docs/apollo-server/getting-started) for how to run queries against this endpoint using Apollo Sandbox.

## Production

Build and run instructions are described at the beginning of the [Dockerfile.prod](Dockerfile.prod).
