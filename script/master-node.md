# Script on Master-node

## Tailscale

```shell
hostname -I
tailscale status
```

Tailscale management

```text
https://console.tailscale.com/admin/machines 
```

## Open WebUI

### Generate secret-key

```shell
openssl rand -hex 32
```

Keep it somewhere and use it every time run a container from the image

### Run a container

Replace `your-secret-key` with an actual one.
```shell
docker run -d -p 127.0.0.1:3000:8080 \
 --add-host=host.docker.internal:host-gateway \
 -v open-webui:/app/backend/data \
 -e WEBUI_SECRET_KEY=your-secret-key \
 --name open-webui \
 --restart always \
 ghcr.io/open-webui/open-webui:slim
```

Open the website on 

```text
# Administrator
http://localhost:3000 

# Public user
https://master-node.tail114197.ts.net 
```