# Mailhog Docker Setup

A simple Docker-based Mailhog setup for local email testing during development.

## Overview

Mailhog is an email testing tool for developers. It captures emails sent from your applications and displays them in a web interface, preventing test emails from being sent to real email addresses.

## Features

- SMTP server on port 1025
- Web UI on port 8025
- Bridge network for easy integration with other Docker containers
- No configuration required for basic usage

## Prerequisites

- Docker
- Docker Compose

## Quick Start

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd mailtrap
```

### 2. Start Mailhog

```bash
docker-compose up -d
```

### 3. Verify It's Running

```bash
docker-compose ps
```

### 4. Access the Web Interface

Open your browser and navigate to:
```
http://localhost:8025
```

## Usage

### Sending Emails to Mailhog

Configure your application to send emails using the following SMTP settings:

- **Host:** `mailhog` (if using Docker network) or `localhost` (if on host machine)
- **Port:** `1025`
- **Username:** (none)
- **Password:** (none)
- **Encryption:** None

### Laravel Configuration

Add these settings to your Laravel project's `.env` file:

```env
MAIL_MAILER=smtp
MAIL_HOST=mailhog
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="noreply@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

#### Laravel in Docker (Same Network)

If your Laravel application is also running in Docker, connect it to the same network:

```yaml
# In your Laravel docker-compose.yml
services:
  app:
    # ... your app configuration
    networks:
      - mailtrap_default

networks:
  mailtrap_default:
    external: true
```

#### Laravel on Host Machine

If your Laravel application runs directly on your host machine (not in Docker):

```env
MAIL_HOST=localhost
# or
MAIL_HOST=127.0.0.1
```

### Other Frameworks/Languages

#### Node.js (Nodemailer)

```javascript
const nodemailer = require('nodemailer');

const transporter = nodemailer.createTransport({
  host: 'localhost',
  port: 1025,
  secure: false,
  ignoreTLS: true
});
```

#### Python (smtplib)

```python
import smtplib

server = smtplib.SMTP('localhost', 1025)
server.sendmail(from_addr, to_addr, msg)
server.quit()
```

#### PHP (Swift Mailer)

```php
$transport = (new Swift_SmtpTransport('localhost', 1025));
$mailer = new Swift_Mailer($transport);
```

## Docker Compose Configuration

```yaml
version: '3.8'

services:
  mailhog:
    image: mailhog/mailhog:latest
    ports:
      - "1025:1025" # SMTP server
      - "8025:8025" # Web UI
    networks:
      - default

networks:
  default:
    driver: bridge
```

## Available Ports

| Port | Service | Description |
|------|---------|-------------|
| 1025 | SMTP | Email submission port |
| 8025 | HTTP | Web interface |

## Commands

### Start Mailhog

```bash
docker-compose up -d
```

### Stop Mailhog

```bash
docker-compose down
```

### View Logs

```bash
docker-compose logs -f mailhog
```

### Restart Mailhog

```bash
docker-compose restart
```

### Remove Everything (including volumes)

```bash
docker-compose down -v
```

## Connecting External Projects

### Option 1: Using the Same Docker Network

For projects in separate docker-compose files:

```yaml
# In your application's docker-compose.yml
networks:
  default:
    external: true
    name: mailtrap_default
```

### Option 2: Creating a Shared Network

Create a shared network first:

```bash
docker network create shared-network
```

Update this project's `docker-compose.yml`:

```yaml
networks:
  default:
    external: true
    name: shared-network
```

Update your application's `docker-compose.yml`:

```yaml
networks:
  default:
    external: true
    name: shared-network
```

## Troubleshooting

### Cannot Connect to Mailhog

1. Verify Mailhog is running:
   ```bash
   docker-compose ps
   ```

2. Check if ports are available:
   ```bash
   netstat -an | grep 1025
   netstat -an | grep 8025
   ```

3. For Docker containers, ensure they're on the same network:
   ```bash
   docker network inspect mailtrap_default
   ```

### Emails Not Appearing

1. Check your application's mail configuration
2. Verify the SMTP host is correct (`mailhog` for Docker, `localhost` for host)
3. Check Mailhog logs:
   ```bash
   docker-compose logs -f mailhog
   ```

### Port Already in Use

If ports 1025 or 8025 are already in use, modify the `docker-compose.yml`:

```yaml
ports:
  - "2025:1025"  # Use port 2025 on host instead
  - "9025:8025"  # Use port 9025 on host instead
```

## Web Interface Features

Access the Mailhog web interface at `http://localhost:8025` to:

- View all captured emails
- Search emails
- Delete emails
- View email source
- View HTML and plain text versions
- Test email rendering

## API Endpoints

Mailhog also provides an HTTP API:

- `GET http://localhost:8025/api/v2/messages` - List all messages
- `DELETE http://localhost:8025/api/v1/messages` - Delete all messages
- `GET http://localhost:8025/api/v1/messages/{id}` - Get specific message
- `DELETE http://localhost:8025/api/v1/messages/{id}` - Delete specific message

## Security Note

**WARNING:** Mailhog is designed for local development only. Do not expose it to the internet or use it in production environments. It has no authentication and should only be used in trusted development environments.

## License

This project uses Mailhog, which is released under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues with Mailhog itself, visit the [official Mailhog repository](https://github.com/mailhog/MailHog).

For issues with this Docker setup, please open an issue in this repository.
