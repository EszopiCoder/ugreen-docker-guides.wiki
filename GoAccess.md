# GoAccess Setup for UGREEN NAS with UGOS
[Official GoAccess Documentation](https://goaccess.io)

## Requirements
- Deployed Nginx Proxy Manager [(guide)](https://github.com/EszopiCoder/ugreen-docker-guides/wiki/Nginx)

## GoAccess Installation on UGREEN NAS with UGOS
1. Go to App Center on UGOS and install Docker. Alternatively, you can install Portainer or other container management software.
2. Docker installation
    1. Open Docker app
    2. On the left hand side, click **Project** and click **Create** button
        - <img src="https://github.com/EszopiCoder/ugreen-docker-guides/blob/7da4fe47c8c72fb9723e57b57fbc51241dc15c89/apps/mealie/img/docker.png"> 
    3. In the **name** field enter: **goaccess**
    4. In the **compose configuration** field, paste the following [yaml file](https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/goaccess/goaccess-docker-compose.yaml)
        - Change **TZ:** to preferred timezone
        - Change file location of logs if needed (if installed using my guide this should be correct)
    5. Click **Deploy** button
3. Portainer installation
    1. Login to Portainer
    2. On the left hand side, click **Home** then **Live connect**
    3. On the left hand side, click **Stacks**
    4. Click **+ Add stack** button
    5. In the **name** field enter: **goaccess**
    6. In the **compose configuration** field, paste the following [yaml file](https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/goaccess/goaccess-docker-compose.yaml)
        - Change **TZ:** to preferred timezone
        - Change file location of logs if needed (if installed using my guide this should be correct)
    7. Click **Deploy the stack** button
4. Go to [NAS IP]:7880 to view dashboard