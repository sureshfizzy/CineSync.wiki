# Installation Guide

## Requirements

- Python 3.x
- Git
- TMDb API Key

### Linux Installation

1. Clone the repository:
```bash
git clone https://github.com/sureshfizzy/CineSync.git
cd CineSync
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

### Windows Installation

1. Install Python from [Python.org](https://www.python.org)
2. Install Git Bash
3. Enable symbolic links during Git Bash installation
4. Edit `.bashrc` to add:
```bash
export MSYS=winsymlinks:nativestrict
```

### Configuration Steps

1. Update the volumes if needed, but do not modify the .env volume.
2. Edit the .env file according to the recommended configurations.
3. Save the file after making the necessary changes.

# Docker Installation

## Pull Docker Image

```bash
# Pull the latest CineSync image
docker pull sureshfizzy/cinesync
```

## Docker Compose Installation (Recommended)

### Create docker-compose.yml
Create a `docker-compose.yml` file with the following configuration:

```yaml
services:
  cinesync:
    image: sureshfizzy/cinesync:latest
    container_name: cinesync
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
    volumes:
      - /home:/home  # Mount home directory to provide access to home files
      - /mnt:/mnt  # Mount /mnt for access to external storage
      - ./db:/app/db  # Mount local db folder to persist database files
      - ./.env:/app/.env
```

To prevent permission issues, update the PUID (Personal User ID) and GUID (Group ID) based on your system 
configuration. You can find these values by running the id command in your terminal. Make sure to 
adjust the configuration accordingly to match the correct PUID and GUID for your environment.

### Run Docker Compose

```bash
# Pull the latest image
docker compose pull cinesync

# Start the container in detached mode
docker compose up -d cinesync

# View logs
docker compose logs -f cinesync
```

## Additional Docker Management Commands

```bash
# Stop the container
docker compose down cinesync

# Update to the latest version
docker compose pull cinesync
docker compose up -d cinesync

# Check container status
docker compose ps cinesync
```

## Supported Architectures

- amd64 (x86_64)
- arm64 (aarch64)

## Notes

- Ensure you have Docker and Docker Compose installed
- Mount directories with appropriate read/write permissions
- Keep your `.env` file properly configured

## Next Steps

1. [Configure your .env file](Configuration)
2. [Learn about usage](Usage)
