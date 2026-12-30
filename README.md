<p align="center">
  <a href="https://www.hangarverse.com/products/team-server"><img src="logo.svg" alt="Hangar Team Server logo" width="96" height="96"></a>
</p>

<h1 align="center">Hangar Team Server</h1>

<p align="center"><strong>Your team's own server for Hangar.</strong></p>

<p align="center">
  <a href="https://www.hangarverse.com/products/team-server"><strong>Website</strong></a> ·
  <a href="https://www.hangarverse.com/download">Download</a> ·
  <a href="https://www.hangarverse.com/docs/team-server">Documentation</a> ·
  <a href="https://www.hangarverse.com/changelog">Changelog</a> ·
  <a href="https://www.hangarverse.com/help">Help</a>
</p>

Hangar Team Server connects the Hangar apps of your team. Everything shared is end-to-end encrypted, so the server holds no keys. It is in beta.

Everything about Hangar Team Server is on **[www.hangarverse.com](https://www.hangarverse.com/products/team-server)**: what it does, the download, the documentation and what is new.

## Install

The [documentation](https://www.hangarverse.com/docs/team-server) describes the install script and how to run the server.

### Docker Compose

**You need:** Linux with Docker Compose 2.24 or newer, your domain pointing to it, ports 80 and
443 free. The file brings Caddy along, which gets the HTTPS certificate on its own.

```sh
mkdir -p /opt/hangar-server && cd /opt/hangar-server
curl -fsSLO https://github.com/feoren/hangar-team-server/releases/latest/download/docker-compose.yml
(umask 077 && printf 'PUBLIC_URL=https://team.example.org\nSERVER_SECRET=%s\n' "$(openssl rand -hex 32)" > .env)
docker compose up -d
docker compose run --rm server create-team you@example.org Team
docker compose run --rm server login-link you@example.org
```

The last line prints your **sign-in link**. **Next:** [connect Hangar](https://www.hangarverse.com/docs/team-server).

### Unraid

**You need:** a reverse proxy for HTTPS, such as Nginx Proxy Manager or SWAG from the Apps tab,
and your domain pointing to it.

1. Open the **Unraid terminal** (the `>_` icon at the top right) and paste:

   ```sh
   mkdir -p /mnt/user/appdata/hangar-server && chown 99:100 /mnt/user/appdata/hangar-server
   wget -qO /boot/config/plugins/dockerMan/templates-user/my-hangar-server.xml https://raw.githubusercontent.com/feoren/hangar-team-server/main/unraid/hangar-server.xml
   openssl rand -hex 32
   ```

   The last line prints your server secret. Copy it.
2. Go to **Docker › Add Container**, pick **hangar-server** under **Template**, fill in
   **Public address** (`https://team.example.org`) and **Server secret**, then click **Apply**.
3. In your reverse proxy, forward your domain to `http://<your Unraid IP>:8080` with a
   certificate and WebSockets on. In Nginx Proxy Manager: **Proxy Hosts › Add**, turn on
   **Websockets Support**, and on the **SSL** tab request a new certificate with **Force SSL**.
4. Back in the terminal, create your team and your sign-in link:

   ```sh
   docker exec hangar-server hangar-server create-team you@example.org Team
   docker exec hangar-server hangar-server login-link you@example.org
   ```

**Next:** [connect Hangar](https://www.hangarverse.com/docs/team-server). Unraid's **Console** menu does not work for this
container (the image has no shell); use the terminal as above.
