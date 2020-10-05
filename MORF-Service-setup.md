All services are implemented in systemd (`/etc/systemd/system`)

To implement a new service do:
1. write a `.service` file in `/etc/systemd/system`
2. write a bash script to be called form the `.service` file in `/opt/...`
3. if the service is to be called from a script use sudo and include the command in `/etc/sudoers.d/morf-one`
4. enable the service if it should start at boot (e.g., `sudo systemctl enable ros-T265.service`)