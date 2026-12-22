# Self-Hosted Local Private Cloud (Nextcloud + MariaDB + Nginx)

A practical deployment write-up and Infrastructure-as-Code (IaC) configuration for turning a repurposed Linux laptop into a self-hosted private cloud over a local Wi-Fi network (LAN), accessible via web browser and the Nextcloud mobile app over HTTPS.

---

## Architecture

All devices communicate over the local Wi-Fi network. **Nginx** acts as a reverse proxy terminating local HTTPS traffic using a self-signed OpenSSL certificate (and redirecting HTTP to HTTPS), forwarding requests internally to the **Nextcloud** container backed by **MariaDB**.

```text
┌───────────────────────────┐         ┌───────────────────────────┐
│   Admin Machine (Client)    │         │  Mobile Phone (Nextcloud)    │
│      SSH (Port 22)          │         │     HTTPS (Port 443)         │
└─────────────┬─────────────┘         └─────────────┬─────────────┘
              │                                        │
             └──────────────┐       ┌──────────────┘
                             ▼       ▼
                   ┌───────────────────────────┐
                   │   Local Wi-Fi Router LAN    │
                   │      (192.168.1.x)          │
                   └─────────────┬─────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                Linux Laptop Server (192.168.1.50)                     │
│                                                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                     Docker Engine                               │  │
│  │                                                                 │  │
│  │   ┌────────────────┐   HTTP:80    ┌───────────────────┐     │  │
│  │   │  Nginx Proxy     ├───────────►│   Nextcloud App     │     │  │
│  │   │ (SSL/OpenSSL)    │             │  (nextcloud-app)    │     │  │
│  │   └────────────────┘              └─────────┬─────────┘     │  │
│  │                                                │ TCP:3306       │  │
│  │                                                ▼                │  │
│  │                                  ┌───────────────────┐        │  │
│  │                                  │   MariaDB 10.11     │        │  │
│  │                                  │  (nextcloud-db)     │        │  │
│  │                                  └───────────────────┘        │  │
│  └───────────────────────────────────────────────────────────┘   │
│               │                               │                       │
│     [nextcloud_data vol]                [db_data vol]                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack
* **Host OS:** Ubuntu / Debian Linux
* **Remote Administration:** OpenSSH
* **Containerization:** Docker & Docker Compose
* **Cloud Application:** Nextcloud (Apache)
* **Database:** MariaDB 10.11
* **Reverse Proxy & TLS:** Nginx (`nginx:alpine`) + OpenSSL self-signed certificates

---

## Repository Structure

```text
local-nextcloud-server/
├── .gitignore          # Excludes .env secrets and private SSL keys
├── .env.example        # Environment variable template
├── docker-compose.yml  # Multi-container stack (Nextcloud, MariaDB, Nginx)
├── nginx.conf          # Reverse proxy, HTTPS redirect, and 10GB upload limit
├── screenshots/        # Deployment verification screenshots
└── README.md           # Full setup and operations write-up
```

---

## Step-by-Step Deployment

### Phase 1: Prepare the Server Laptop (Run Locally on Server)

1. **Update packages and install OpenSSH Server:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install openssh-server -y
   sudo systemctl enable --now ssh
   ```

2. **Verify SSH and find the laptop's Local IP:**
   ```bash
   sudo systemctl status ssh
   hostname -I
   ```
   *(Note the local IP, e.g., `192.168.1.50`. Reserve this IP in your router's DHCP settings so it stays static across reboots.)*

3. **Keep the server running when the laptop lid is closed (Optional):**
   ```bash
   sudo nano /etc/systemd/logind.conf
   ```
   Uncomment and set:
   ```text
   HandleLidSwitch=ignore
   HandleLidSwitchExternalPower=ignore
   ```
   Apply the change:
   ```bash
   sudo systemctl restart systemd-logind
   ```

---

### Phase 2: Remote Access & Docker Installation (Run via SSH)

1. **SSH into the server laptop from your admin machine:**
   ```bash
   ssh <username>@192.168.1.50
   ```

2. **Install Docker, Docker Compose, Git, and OpenSSL:**
   ```bash
   sudo apt update
   sudo apt install docker.io docker-compose-v2 git openssl -y
   sudo systemctl enable --now docker
   ```

3. **Allow your user to run Docker without `sudo`:**
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```

---

### Phase 3: Configure & Deploy the Stack

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)tech1rag/local-nextcloud-server.git
   cd local-nextcloud-server
   ```

2. **Create and configure your `.env` file:**
   ```bash
   cp .env.example .env
   nano .env
   ```
   Set `SERVER_IP` to your server's actual local IP and replace the placeholder database passwords.

3. **Generate a local self-signed SSL certificate for Nginx:**
   *(Replace `192.168.1.50` with your server's local IP in both flags below.)*
   ```bash
   mkdir -p certs
   openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout certs/nextcloud.key \
     -out certs/nextcloud.crt \
     -subj "/CN=192.168.1.50" \
     -addext "subjectAltName=IP:192.168.1.50"
   ```

4. **Start the containers:**
   ```bash
   docker compose up -d
   ```

5. **Verify all services are healthy:**
   ```bash
   docker compose ps
   ```

---

### Phase 4: Initialization & Mobile App Connection

1. **Web Initialization:**
   * On any device on the same Wi-Fi, open a browser and go to `https://<SERVER_IP>`.
   * Bypass the self-signed certificate warning (**Advanced → Proceed**).
   * Create your Nextcloud Admin username and password to complete initialization.

2. **Connect the Nextcloud Mobile App:**
   * Connect your phone to the **same local Wi-Fi network**.
   * Install the official **Nextcloud** app (Android / iOS).
   * Tap **Log In** and enter:
     ```text
     https://<SERVER_IP>
     ```
   * Accept/trust the self-signed SSL certificate when prompted.
   * Sign in and optionally enable **Auto Upload** in app settings for automatic local photo/video backups.

---

## Verification

* **Running Containers (`docker compose ps`):**
  ![Docker Compose Status](screenshots/docker-ps.png)

* **Nextcloud Dashboard over Local HTTPS:**
  ![Nextcloud HTTPS Dashboard](screenshots/nextcloud-ui.png)

---

## Operations & Troubleshooting

* **Stream live logs (all services or Nginx specifically):**
  ```bash
  docker compose logs -f
  docker compose logs -f nginx
  ```

* **Reload after editing `.env` or `nginx.conf`:**
  ```bash
  docker compose down
  docker compose up -d
  ```

* **Check Docker volume disk usage:**
  ```bash
  docker system df -v
  ```

* **Add a new trusted IP if your LAN IP changes:**
  ```bash
  docker exec -u www-data nextcloud-app php occ config:system:set trusted_domains 1 --value=192.168.1.55
  ```

* **Stop containers without deleting stored files:**
  ```bash
  docker compose down
  ```
