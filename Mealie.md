# Mealie Setup for UGREEN NAS with UGOS
[Official Mealie Documentation](https://docs.mealie.io)

## Mealie Installation on UGREEN NAS with UGOS
1. Go to App Center on UGOS and install Docker. Alternatively, you can install Portainer or other container management software.
2. Create folders on NAS
    1. Go to Files app and navigate to docker folder
    2. Create a folder and name it **mealie**
    3. Create two subfolders within **mealie** and name them: **data** and **db**
3. Docker installation
    1. Open Docker app
    2. On the left hand side, click **Project** and click **Create** button
        - <img src="https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/img/docker.png"> 
    3. In the **name** field enter: **mealie**
    4. In the **compose configuration** field, paste the following [yaml file](https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/mealie/mealie-docker-compose.yaml)
        - Change **TZ:** to preferred [timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
        - Change **BASE_URL:** to NAS IP address
    5. Click **Deploy** button
4. Portainer installation
    1. Login to Portainer
    2. On the left hand side, click **Home** then **Live connect**
    3. On the left hand side, click **Stacks**
    4. Click **+ Add stack** button
    5. In the **name** field enter: **mealie**
    6. In the **compose configuration** field, paste the following [yaml file](https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/mealie/mealie-docker-compose.yaml)
        - Change **TZ:** to preferred [timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
        - Change **BASE_URL:** to NAS IP address
    7. Click **Deploy the stack** button
5. Go to [NAS IP]:9925/login and login using default login information shown on screen. Set username/email and password.