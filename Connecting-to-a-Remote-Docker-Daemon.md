Create the directory to store the configuration file.

`sudo mkdir -p /etc/systemd/system/docker.service.d`

Create a new file to store the daemon options.

`sudo nano /etc/systemd/system/docker.service.d/options.conf`

Now make it look like this and save the file when you're done:

`[Service]`
`ExecStart=`
`ExecStart=/usr/bin/dockerd -H unix:// -H tcp://0.0.0.0:2375`

Reload the systemd daemon.

`sudo systemctl daemon-reload`

Restart Docker.

`sudo systemctl restart docker`

Once Done, we are able to connect to the Docker Deamon running on the remote host by triggering docker command as 

`docker -H tcp://<hostname>:2375 <docker-command>`

If you want to set DOCKER_HOST by default so it always connects remotely you can export it in your ~/.bashrc file. Here’s an example of that as a 1 liner:

`echo "export DOCKER_HOST=tcp://X.X.X.X:2375" >> ~/.bashrc && source ~/.bashrc`
