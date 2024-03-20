All AI-Dock containers bundle a common set of software packages to provide a consistent work environment with a minimal amount of setup required.

## AI Dock Service Portal

The service portal is comprised of four parts which are designed to tie the user experience together. By default it will be exposed on port `1111` unless overridden with environment variable `SERVICEPORTAL_PORT_HOST`.

### Login

<p align="center">
  <img src="https://github.com/ai-dock/base-image/assets/8018501/5e446cfa-76f4-4f02-8f2d-97602e199f83" alt="Service Portal Login">
</p>

The login screen protects all exposed web services.  You can set the credentials by giving the required values to `WEB_USERNAME` and `WEB_PASSWORD` environment variables.

When these values are not set, the default username is `user` and the password will be generated at runtime.

If you need to access an API without logging in, you can authenticate with either Basic Auth or with a Bearer token.  The values will be stored in the environment variables `WEB_PASSWORD_B64` and `WEB_TOKEN` respectively.

To disable authentication you can set `WEB_ENABLE_AUTH=false`

>[!NOTE]  
>You can use `set-web-credentials.sh <username> <password>` to change the username and password in a running container.

### Service List

<p align="center">
  <img src="https://github.com/ai-dock/base-image/assets/8018501/3281db2a-35e5-4da9-b1db-8d96f951a2f9" alt="Service List">
</p>

The service list provides a list of running applications and gives up to three links for each.  

The `Direct / Default` link will point to the container's IP address and relevant port for the service.

You may also access services using tunnels provided by Cloudflare.  Both named and quick tunnels are available. See the cloudflared section for more details.


### Log Viewer

<p align="center">
  <img src="https://github.com/ai-dock/base-image/assets/8018501/a63d8317-ab9d-4227-9818-c2c60b07f5c3" alt="Log Viewer">
</p>

The log viewer simply displays the container logs. It is updated every second and is a quick and easy way to view application output.  General logs are stored in `/var/log/` and process specific logs can be found at `/var/log/supervisor/`.


### Process Manager

<p align="center">
  <img src="https://github.com/ai-dock/base-image/assets/8018501/95c806b9-113e-412f-a240-32aa71220611" alt="Process Manager">
</p>

All running processes are managed by `supervisord`.  The web based process manager provides a simple means to control these processes.  You can also manage them from the command line with `supervisorctl`.

>[!NOTE]  
>The screenshots provided in this section are from [ai-dock/linux-desktop](https://github.com/ai-dock/linux-desktop). Not all services listed will be present in non-desktop containers

## Caddy

This is a simple webserver acting as a reverse proxy.

Caddy is used to enable authentication for all web services and is installed at `/opt/caddy` inside the container.  To learn more about Caddy and its configuration options you can visit the [project homepage](https://caddyserver.com/).


