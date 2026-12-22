# Self-Hosted Local Private Cloud (Nextcloud + Docker Compose + Caddy)

A practical deployment guide and Infrastructure-as-Code (IaC) configuration for turning a repurposed Linux laptop into a private cloud storage server over a local Wi-Fi network (LAN), accessible via web browser and the Nextcloud mobile app over HTTPS.

---

## Architecture

All devices communicate strictly over the local Wi-Fi network. Caddy acts as a reverse proxy terminating local HTTPS traffic using an auto-generated internal TLS certificate, forwarding requests to the Nextcloud container backed by MariaDB.

```text
┌───────────────────────────┐         ┌───────────────────────────┐
│   Admin Machine (Client)  │         │  Mobile Phone (Nextcloud) │
│      SSH (Port 22)        │         │     HTTPS (Port 443)      │
└─────────────┬─────────────┘         └─────────────┬─────────────┘
              │                                     │
              └──────────────┐       ┌──────────────┘
                             ▼       ▼
                   ┌───────────────────────────┐
                   │   Local Wi-Fi Router LAN  │
                   │      (192.168.1.x)        │
                   └─────────────┬─────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                Linux Laptop Server (192.168.1.50)                     │
│                                                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                     Docker Engine                               │  │
│  │                                                                 │  │
│  │   ┌────────────────┐   HTTP:80   ┌───────────────────┐      │   │
│  │   │  Caddy Proxy   ├────────────►│   Nextcloud App     │      │   │ 
│  │   │ (tls internal) │             │  (nextcloud-app)     │      │   │
│  │   └────────────────┘             └─────────┬─────────┘      │   │
│  │                                            │ TCP:3306           │  │
│  │                                            ▼                    │  │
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
* **Cloud Platform:** Nextcloud (Apache)
* **Database:** MariaDB 10.11
* **Reverse Proxy & TLS:** Caddy (`tls internal` for local HTTPS)

---

## Step-by-Step Deployment

### Phase 1: Prepare the Server Laptop (Run Locally on Server)

1. **Update packages and install OpenSSH Server:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install openssh-server -y
   sudo systemctl enable --now ssh
   ```

2. **Check SSH status and get the laptop's Local IP:**
   ```bash
   sudo systemctl status ssh
   hostname -I
   ```
   *(Note the local IP address, e.g., `192.168.1.50`. Reserve this IP in your Wi-Fi router's DHCP settings so it doesn't change after reboots.)*

3. **Optional — Keep server awake when laptop lid is closed:**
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

1. **Connect to the server laptop from your main machine:**
   ```bash
   ssh <username>@192.168.1.50
   ```

2. **Install Docker and Docker Compose:**
   ```bash
   sudo apt update
   sudo apt install docker.io docker-compose-v2 git -y
   sudo systemctl enable --now docker
   ```

3. **Allow your user to run Docker without `sudo`:**
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```

---

### Phase 3: Deploy the Nextcloud Stack

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/local-nextcloud-server.git
   cd local-nextcloud-server
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   nano .env
   ```
   Update `SERVER_IP` with your server's actual local IP and set strong database passwords.

3. **Launch the containers:**
   ```bash
   docker compose up -d
   ```

4. **Verify all three containers are running:**
   ```bash
   docker compose ps
   ```

---

### Phase 4: Initialization & Mobile App Setup

1. **Web Initialization:**
   * On any device connected to the same Wi-Fi, open a browser and navigate to `https://<SERVER_IP>`.
   * Bypass the browser warning for the self-signed certificate (**Advanced -> Proceed**).
   * Create the Nextcloud Admin username and password and finish the setup.

2. **Connect the Nextcloud Mobile App:**
   * Ensure the phone is connected to the **same local Wi-Fi network**.
   * Install the official **Nextcloud** app (Android / iOS).
   * Tap **Log In** and enter the server address:
     ```text
     https://<SERVER_IP>
     ```
   * When prompted about the untrusted/self-signed SSL certificate, accept/trust it to establish the encrypted local connection.
   * Sign in with your Nextcloud credentials and optionally enable **Auto Upload** in app settings for automatic photo/video backups.

---

## Operations & Troubleshooting Commands

* **View live logs for all services (or a specific container):**
  ```bash
  docker compose logs -f
  docker compose logs -f caddy
  ```

* **Restart the stack after editing `.env` or `Caddyfile`:**
  ```bash
  docker compose down
  docker compose up -d
  ```

* **Check disk usage of Docker volumes:**
  ```bash
  docker system df -v
  ```

* **Manually add another trusted IP/domain to Nextcloud if your LAN IP changes:**
  ```bash
  docker exec -u www-data nextcloud-app php occ config:system:set trusted_domains 1 --value=192.168.1.55
  ```

* **Stop and remove containers (preserves stored files in volumes):**
  ```bash
  docker compose down
  ```
