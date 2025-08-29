# Server management notes

## Users and access

### Adding a user

1. Connect to the server via SSH.
2. Use the `adduser` command followed by the username to create a new user.
3. Set a password for the new user when prompted.
4. Add the user to any necessary groups using the `usermod -aG` command.
5. Configure SSH access for the user if needed by adding their public key to the `~/.ssh/authorized_keys` file.

```sh
username=patrick

adduser $username
usermod -aG sudo $username

# to remove sudo again
uusermod -
```

```sh
$machine='192.168.1.172'
$username='patrick'
cat .\.ssh\id_ed25519.pub | ssh $username@$machine 'umask 077; mkdir -p ~/.ssh && touch ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys && cat >> ~/.ssh/authorized_keys'

ssh $username@$machine
```

### Disable password login

```sh
sudo nano /etc/ssh/sshd_config
```

Find the line that says `#PasswordAuthentication yes` and change it to `PasswordAuthentication no`. Then restart the SSH service:

```sh
sudo systemctl restart sshd
```


## New VM Setup

- Set machine to q35.
- Always install the QEMU guest agent for better performance and management.
- BIOS: recommended to enable UEFI and select a EFI storage option.
- If a lot of disk I/O is expected, set the cache to write through.

### Change to static ip

1. Edit `/etc/network/interfaces`:

```bash
sudo nano /etc/network/interfaces
```

2. Change the interface configuration from dhcp to static:

```ini
auto ens18
iface ens18 inet static
    address 192.168.1.x/24
    gateway 192.168.1.1
    dns-nameservers 192.168.1.150
```

3. Restart networking:

```bash
sudo systemctl restart networking
```

4. Verify the configuration:

```bash
ip addr show ens18
ping -c 3 8.8.8.8
```

5. (If changing the ip of the proxmox ve vm)

Update the proxmox ve host file `/etc/hosts` to reflect the new ip address.

```bash
sudo nano /etc/hosts
```

Change the line with the old ip to the new one:

```hosts
192.168.1.x    hostname
```


## DNS and Nginx

### Install Nginx (Debian)

```sh
sudo apt update
sudo apt install curl gnupg2 ca-certificates lsb-release debian-archive-keyring

curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null
gpg --dry-run --quiet --no-keyring --import --import-options import-show /usr/share/keyrings/nginx-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] http://nginx.org/packages/debian `lsb_release -cs` nginx" | sudo tee /etc/apt/sources.list.d/nginx.list

echo -e "Package: *\nPin: origin nginx.org\nPin: release o=nginx\nPin-Priority: 900\n" | sudo tee /etc/apt/preferences.d/99nginx

sudo apt install nginx
```


### Cloudflare Certbot setup

Follow the instructions at:
https://certbot.eff.org/instructions?ws=nginx&os=pip&tab=wildcard

Make a secrets file as root:
```sh
sudo su

mkdir -p ~/.secrets/certbot
nano ~/.secrets/certbot/cloudflare.ini
chmod 700 ~/.secrets/certbot
chmod 600 ~/.secrets/certbot/cloudflare.ini
```

Install and configure Certbot:
```sh
sudo apt update
sudo apt install python3 python3-dev python3-venv libaugeas-dev gcc
sudo python3 -m venv /opt/certbot/
sudo /opt/certbot/bin/pip install --upgrade pip
sudo /opt/certbot/bin/pip install certbot certbot-nginx
sudo ln -s /opt/certbot/bin/certbot /usr/bin/certbot
sudo /opt/certbot/bin/pip install certbot-dns-cloudflare

# As root
sudo su
certbot certonly --dns-cloudflare --dns-cloudflare-credentials ~/.secrets/certbot/cloudflare.ini -d <domain>.bmstack.net -i nginx

echo "0 0,12 * * * root /opt/certbot/bin/python -c 'import random; import time; time.sleep(random.random() * 3600)' && sudo certbot renew -q" | sudo tee -a /etc/crontab > /dev/null

# [Monthly] Upgrade certbot
sudo /opt/certbot/bin/pip install --upgrade certbot certbot-nginx certbot-dns-cloudflare
```

### Add sites to DNS and Nginx

DNS:
1. Open adguard.bmstack.net
2. Go to the DNS settings -> DNS rewrites.
3. Add a new DNS rewrite for the site.

Nginx:
1. Add a new site under `/etc/nginx/sites-available/` with the following content:

```conf
server {
    listen 80;
    server_name <name>.bmstack.net;

    # Redirect all HTTP to HTTPS
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name adguard.bmstack.net;

    # Using Let's Encrypt certificates
    ssl_certificate /etc/letsencrypt/live/bmstack.net/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bmstack.net/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass https://192.168.1.<ip>:<port>;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # For Pterodactyl servers
        #proxy_redirect off;
        #proxy_buffering off;
        #proxy_request_buffering off;
    }
}
```

2. Test the Nginx configuration for syntax errors.

```sh
sudo nginx -t
```

3. Enable the site

```sh
sudo ln -s /etc/nginx/sites-available/<name>.bmstack.com /etc/nginx/sites-enabled/
```

4. Reload Nginx to apply the changes.

```sh
sudo systemctl reload nginx
```





## Deploy docker containers

### Using docker context

1. Create a new docker context:

```sh
docker context create <context_name> --docker "host=ssh://<user>@<host>"
```

3. Deploy compose up
```sh
docker --context <context_name> compose up -d

# or
docker context use <context_name>
docker compose up -d
```

## Pterodactyl

### Configuring wings

Given that we are running the dashboard behind a reverse proxy, we need to make sure that the wing is using SSL too otherwise the browser will block the requests.
To get SSL working make sure to use the steps from the Cloudflare Certbot setup, but without Nginx.

### Edit panel configs

```sh
sudo nano /var/www/pterodactyl/.env
sudo nano /etc/nginx/sites-available/pterodactyl.conf
```

### Edit wings config

```sh
sudo nano /etc/pterodactyl/config.yml
```