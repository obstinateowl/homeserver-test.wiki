April 9 Enabled UFW
April 9 19:00:
* Added UFW rule for OpenSSH
* Added UFW rule for MQTT Ports (1883/8883)
* Created directory for Frigate Container (/etc/frigate)
* Created compose & config yaml files for Frigate
* Ran into permissions error trying to run sudo docker compose up

April 10 09:00:
* Added user to docker group as per: https://stackoverflow.com/questions/48957195/how-to-fix-docker-got-permission-denied-issue
* Added UFW rule for Frigate ports (5000/1935)
* Still getting permissions error
* tried changing ownership of docker socket with "sudo chown $USER /var/run/docker.sock"
* no change
* tried adding execute permissions to file - no change reverted
* may be issue with the Snap version, proceeding with installing docker via approach in: https://docs.docker.com/compose/gettingstarted/
* permission error fixed. now getting error from frigate image ref
* updating compose file as per example at: https://docs.frigate.video/frigate/installation/
* removed incorrect frigate port permissions
* ufw allowed ports 8971, 8554, 8555
* ran docker compose
* frigate successfully running
* recomposed frigate after adding proper folder locations for config & media

![image](https://github.com/user-attachments/assets/59b3fbca-468b-48d9-8b4b-240e1cda2c5b)

* updated config as per example in thread: https://community.home-assistant.io/t/tapo-cameras-with-frigate/618520
* successfully able to view camera on frigate UI at :8971 (audio doesn't appear to be working)
* test installation of MQTT as per: https://www.howtoforge.com/how-to-install-mosquitto-in-ubuntu-22-04/
* server started successfully after reboot
* created user for mqtt "ha" pw: "HappyHome37"