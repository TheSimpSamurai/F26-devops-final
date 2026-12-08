# URL Shortener

This project deploys a Node.js URL shortener application using Docker and Ansible on a Google Cloud VM.

## Docker

Build the image:

```bash
docker build -t url-shortener .
```

Run the container:

```bash
docker run -d --name url-shortener -p 3000:3000 url-shortener
```

The application runs on port 3000.

## Ansible Setup

Install Ansible on the master VM:

```bash
sudo apt update
sudo apt install ansible git -y
```

Install the required Docker collection:

```bash
ansible-galaxy collection install community.docker
```

## Configuration

Edit `inventory.ini` with the working VM's IP address, username, and SSH private key location.

Make sure the master VM has SSH access to the working VM.

## Deployment

Test the connection:

```bash
ansible all -i inventory.ini -m ping
```

Run the deployment:

```bash
ansible-playbook -i inventory.ini deploy.yml
```

The playbook installs Docker, clones the repository, builds the image, and starts the application.

## Testing

SSH into the working VM and run:

```bash
curl -i http://localhost:3000/
```

Create a shortened URL:

```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```

Repeat the request to test duplicate prevention.

Test redirection using the generated ID:

```bash
curl -i http://localhost:3000/YOUR_ID
```

Test invalid input:

```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"not-a-url"}'
```

## Notes

- The application uses port 3000.
- Shortened URLs are stored in memory and are lost when the container restarts.
- ChatGPT was used for assistance with Docker, Ansible, troubleshooting, and documentation. Configurations were tested by building the Docker image, running the Ansible playbook, and testing the application with curl.