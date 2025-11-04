# Filebrowser Setup for UGREEN NAS with UGOS
[Official Filebrowser Documentation](https://filebrowser.orgo)

## Filebrowser Installation on UGREEN NAS with UGOS
1. Go to App Center on UGOS and install Docker. Alternatively, you can install Portainer or other container management software.
2. Create folders on NAS
    1. Go to Files app and navigate to docker folder
    2. Create a folder and name it **filebrowser**
    3. Create two subfolders within **filebrowser** and name them: **config** and **database**
    4. Within **database**, upload [filebrowser.db](https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/filebrowser/filebrowser.db)
3. Docker installation
    1. Open Docker app
    2. On the left hand side, click **Project** and click **Create** button
        - <img src="https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/img/docker.png"> 
    3. In the **name** field enter: **filebrowser**
    4. In the **compose configuration** field, paste the following [yaml file](https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/filebrowser/docker-compose.yaml)
         - Change volume mounts as necessary
    5. Click **Deploy** button
4. Portainer installation
    1. Login to Portainer
    2. On the left hand side, click **Home** then **Live connect**
    3. On the left hand side, click **Stacks**
    4. Click **+ Add stack** button
    5. In the **name** field enter: **filebrowser**
    6. In the **compose configuration** field, paste the following [yaml file](https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/filebrowser/docker-compose.yaml)
        - Change volume mounts as necessary
    7. Click **Deploy the stack** button
5. Go to [NAS IP]:8511/login. To find the first time login info, go to the container logs in Docker or Portainer.

## How to create filebrowser.db file
1. On UGOS, go to Control Panel -> Terminal -> Enable SSH. Click **Apply** button.
    - <img src="https://github.com/EszopiCoder/ugreen-docker-guides/blob/main/apps/img/enable-ssh.png">
2. On desktop, open Terminal (Mac) or Command Prompt (Windows) and type the following command `ssh [admin account name]@[NAS IP] -p22` and hit **Enter/Return** button on your keyboard.
    - Example: `ssh administrator@192.168.1.1 -p22`
3. You be prompted to enter the password for the admin account for your NAS. Type the password in and hit **Enter/Return** button on your keyboard. Note: You will not see anything being typed on screen.
4. Type the following command `sudo su -` and hit **Enter/Return** button on your keyboard. You will be prompted again for your password.
5. Type the following command `cd /volume1/docker/filebrowser/database` and hit **Enter/Return** button on your keyboard.
6. Type the following command `touch filebrowser.db` and hit **Enter/Return** button on your keyboard.
7. Type the following command `ls` and hit **Enter/Return** button on your keyboard. You should see the filebrowser.db file you created.
8. On UGOS, disable SSH (see step 1)
9. Restart container in Docker on UGOS or in Portainer