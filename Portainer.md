# Portainer Setup for UGREEN NAS with UGOS
[Official Portainer Documentation](https://docs.portainer.io/start/install-ce/server/docker/linux)

## Portainer Installation on UGREEN NAS with UGOS
1. Go to App Center on UGOS and install Docker
2. Docker installation
    1. Open Docker app
    2. On the left hand side, click **Project** and click **Create** button
        - <img src="https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/img/docker.png"> 
    3. In the **name** field enter: **portainer**
    4. In the **compose configuration** field, paste the following [yaml file](https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/portainer/portainer-docker-compose.yaml)
        - Default port is 9443:9443. Since those ports were already occupied, I used 9000:9000 instead.
    5. Click **Deploy** button
3. Go to [NAS IP]:9000 to open Portainer and complete setup