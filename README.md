# Netbird Relay Configuration with Caddy and deSEC

This repository contains the configuration and setup instructions for running a [Netbird](https://netbird.io/) relay using [deSEC](https://desec.io/) for DNS management and [Caddy](https://caddyserver.com/) to automatically handle TLS certificate creation and renewal.  
The setup requires only a single port to be open on the router because Caddy uses [DNS-01 challenge](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge) for certificate acquisition. In addition it's possible to use Dynamic DNS if you don't have a static IPv4 address.

## Prerequisites

- A port forwarded on your router from your desired external port (`EXPOSED_PORT` inside [`.env`](./.env.example)) to the internal Caddy port (`EXPOSED_CADDY_PORT` inside [`.env`](./.env.example)) for exposing the relay through Caddy.
- Docker and Docker Compose installed.
- A registered domain at [deSEC](https://desec.io/).

## Required files
- `Caddyfile`: Configuration file for Caddy
- `Dockerfile`: Dockerfile to build the custom Caddy image with the necessary plugins.
- `.env`: Environment variables for Docker Compose
- `caddy.env`: Environment variables specifically for the Caddy container.
- `relay.env`: Environment variables for the Netbird relay container.

Templates for all these files are provided in the repository.

## Setup Instructions

### 1. Choose Your Configuration
Your choice depends on whether you have a static IP or need Dynamic DNS.

- **Static IP**  
If you have a static public IP and have already configured an A record in deSEC, use the standard `dns01` files:
    ```bash
    cp Dockerfile.dns01 Dockerfile
    cp Caddyfile.dns01 Caddyfile
    ```

- **Dynamic DNS**  
    If your public IP address changes, use the `dns01_dyndns` configuration files:
    ```bash
    cp Dockerfile.dns01_dyndns Dockerfile
    cp Caddyfile.dns01_dyndns Caddyfile
    ```

### 2. Configure Environment Variables
First, copy the example environment files, removing the `.example` extension.
```bash
cp .env.example .env
cp caddy.env.example caddy.env
cp relay.env.example relay.env
```

Next, edit the variables inside [`.env`](./.env), [`caddy.env`](./caddy.env) and [`relay.env`](./relay.env) to match your setup.  
**Note**: For security, it is highly recommended to create a dedicated, minimally-scoped API token for deSEC, as detailed in the [section below](#generating-a-scoped-desec-token).


### 3. Start the Relay Server
Once your configuration is complete, launch the services using Docker Compose.
```bash
docker compose up -d
```
It may take some minutes for Caddy to obtain the TLS certificates from Let's Encrypt. You can check the logs with `docker compose logs -f caddy`.

## Generating a scoped deSEC token
For better security, you should create a deSEC API token with the minimum permissions required. To do this, you first need a primary token with the `Can manage tokens` permission enabled. You can create this initial token from the deSEC web interface under `Token Management`.

In the `curl` commands below, replace the following placeholders:
- `{TOKEN_MANAGE_TOKEN}`: Your primary deSEC token that can manage other tokens.
- `{DOMAIN}`: Your deSEC domain (e.g., `example.dedyn.io`). This matches `EXPOSED_DOMAIN` in [`.env`](./.env).
- `{SUBNAME}`: The subdomain for your relay (e.g., `relay`). This matches `EXPOSED_SUBNAME` in [`.env`](./.env).
- `{YOUR_PUBLIC_IP}`: Your static public IPv4 address (only for the static IP setup).
- `{ID_TOKEN}`: The `id` of the new token you create in step 1.

### 1. Create the new token
Choose the command that matches your configuration.

- **For Static IP**
    ```bash
    curl --location 'https://desec.io/api/v1/auth/tokens/' \
    --header 'Authorization: Token {TOKEN_MANAGE_TOKEN}' \
    --header 'Content-Type: application/json' \
    --data '{
        "name": "DNS01 Token for {SUBNAME}.{DOMAIN}",
        "allowed_subnets": ["{YOUR_PUBLIC_IP}/32"]
    }'
    ```

- **For Dynamic DNS**
    ```bash
    curl --location 'https://desec.io/api/v1/auth/tokens/' \
    --header 'Authorization: Token {TOKEN_MANAGE_TOKEN}' \
    --header 'Content-Type: application/json' \
    --data '{
        "name": "dynDNS Token for {SUBNAME}.{DOMAIN}"
    }'
    ```

From the JSON response, copy these two values:
- `id`: This is your `{ID_TOKEN}` for the next step.
- `token`: This is the value for the `DESEC_TOKEN` variable in your [`caddy.env`](./caddy.env) file.


### 2. Set Token Policies

Now, we'll apply policies to the token you just created to restrict its permissions.

- **Deny all**  
This policy denies all write permissions
    ```bash
    curl --location 'https://desec.io/api/v1/auth/tokens/{ID_TOKEN}/policies/rrsets/' \
    --header 'Authorization: Token {TOKEN_MANAGE_TOKEN}' \
    --header 'Content-Type: application/json' \
    --data '{
        "domain": null,
        "subname": null,
        "type": null,
        "perm_write": false
    }'
    ```

- **Allow DNS-01 Challenge**  
This policy allows the token to create the `TXT` record required for the Let's Encrypt DNS-01 challenge.
    ```bash
    curl --location 'https://desec.io/api/v1/auth/tokens/{ID_TOKEN}/policies/rrsets/' \
    --header 'Authorization: Token {TOKEN_MANAGE_TOKEN}' \
    --header 'Content-Type: application/json' \
    --data '{
        "domain": "{DOMAIN}",
        "subname": "_acme-challenge.{SUBNAME}",
        "type": "TXT",
        "perm_write": true
    }'
    ```

- **Allow Dynamic DNS Updates (Only for DynDNS Setup)**  
If using the Dynamic DNS setup, this policy allows the token to update the A record.
    ```bash
    curl --location 'https://desec.io/api/v1/auth/tokens/{ID_TOKEN}/policies/rrsets/' \
    --header 'Authorization: Token {TOKEN_MANAGE_TOKEN}' \
    --header 'Content-Type: application/json' \
    --data '{
        "domain": "{DOMAIN}",
        "subname": "{SUBNAME}",
        "type": "A",
        "perm_write": true
    }'
    ```

### 3. Check Token Policies

You can verify the policies applied to the token with the following command.

```bash
curl --location 'https://desec.io/api/v1/auth/tokens/{ID_TOKEN}/policies/rrsets/' \
--header 'Authorization: Token {TOKEN_MANAGE_TOKEN}'
```