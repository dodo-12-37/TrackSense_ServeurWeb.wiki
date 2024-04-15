There is a possibility to host your API server and your database on your own. To do this, you can follow the following steps.

## Required Hardware

- A computer that is always on (Windows 10 minimum, Linux, or Mac)
- Docker: [Installation Procedure](https://docs.docker.com/engine/install/)
- Internet access

## Steps

1. Create a directory on your computer.
2. Download the docker-compose.yaml file available [here](https://github.com/dodo-12-37/TrackSense_ServeurWeb/blob/main/docker-compose.yaml) and place it in the directory.
    > ![docker-compose](./Documentation/images/Download_docker-compose.PNG)
3. Download the SQL script available [here](https://github.com/dodo-12-37/TrackSense_BD/blob/main/src/script_MySQL.sql) and place it in the directory.
    > ![SQL script](./Documentation/images/Download_script_sql.PNG)
4. Verify that Docker is running.
5. Open a terminal in the created directory.
6. Execute the following command: `docker-compose up -d`.
    1. Docker will download the necessary images.
        > ![docker-compose](./Documentation/images/Docker-compose_up_1.PNG)
    2. Docker will then create the containers: your web application and your database.
        > ![docker-compose](./Documentation/images/Docker-compose_up_2.PNG)
7. Verify that everything is working with the `docker-compose ps` command. The status should show as `Up`.
    > ![SQL script](./Documentation/images/Docker-compose_ps.PNG)
8. Open your browser and enter the following URL: `localhost/swagger`.
    > ![SQL script](./Documentation/images/Browser_swagger.PNG)
9. Your servers are up and running!
10. You can now retrieve your computer's IP address. Use the `ipconfig` command in a terminal if you are on Windows. On Linux, you can use the `ifconfig` command. Once you have installed the mobile application, you can update it with your IP address (procedure [here](https://github.com/dodo-12-37/TrackSense_AppMobile/wiki/User-Manual_en-US#edit-the-api-link)).
11. !! ATTENTION !! Your server is only accessible from the network where your computer is located. To make it accessible from outside, you can use a service like [ZeroTier](https://www.zerotier.com/download/).
12. You can proceed to the next step [here](https://github.com/dodo-12-37/TrackSense/wiki/Home_en-US#4-mobile-application).

## Troubleshooting

- If you need to restart your servers, return to the directory where your docker-compose.yaml and script_MySQL.sql files are located, open a terminal, and execute the `docker-compose up -d` command.
