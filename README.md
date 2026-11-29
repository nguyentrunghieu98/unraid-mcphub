# MCPHub for Unraid

[Tiếng Việt](README.vi.md)

Unraid Docker Manager template for [MCPHub](https://github.com/samanhappy/mcphub), using the official `samanhappy/mcphub:1.3.2` image.

## Installation

1. Download the [MCPHub template](templates/mcphub.xml?raw=1) and save it as `/boot/config/plugins/dockerMan/templates-user/my-MCPHub.xml` on Unraid.
2. Open **Docker → Add Container** and select **MCPHub** under **User templates**.
3. Select **Network Type → Custom: appnet**. The `appnet` Docker network must already exist.
4. Keep the default WebUI port `3001` or choose an available host port. Click **Apply**.
5. Open **WebUI** from the container menu and sign in as `admin`. If you left **Initial admin password** blank, look for `Generated admin password` in **Logs** after the first start.

Containers on `appnet` can reach MCPHub at `http://MCPHub:3000`. MCPHub stores its settings, users, and credentials in `/mnt/user/appdata/mcphub`. Keep this directory when updating or reinstalling the container.
