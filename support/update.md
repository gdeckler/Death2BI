Stop the service and back up state and reports first. Retain the Compose project name, volume, mounts and custom settings. Replace the application and build files with the new package. In the Docker Desktop project folder, rebuild and recreate the service.

docker --context desktop-linux compose build --pull
docker --context desktop-linux compose up -d --no-build --force-recreate

A rebuild alone leaves an existing container running the old version. Keep the state volume when recreating the service. Check that reports and settings survived the update.
