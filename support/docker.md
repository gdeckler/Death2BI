Use Docker Desktop in Linux containers mode. The Docker ZIP contains build files for Linux amd64. Extract it and open PowerShell in the directory containing Dockerfile and compose.yaml. Verify the engine, build and start the service, then check its status.

docker --context desktop-linux version
docker --context desktop-linux compose up -d --build
docker --context desktop-linux compose ps

Open the browser on the host using local port 8766. The supplied Compose mapping sends that traffic to container port 8765 and limits it to the local host.
