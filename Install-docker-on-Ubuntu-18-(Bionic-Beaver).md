# Uninstall old versions
```
sudo apt-get remove docker docker-engine docker.io containerd runc
```

# Install docker from package
Go to https://download.docker.com/linux/ubuntu/dists/bionic/pool/stable/amd64/ and download the `.deb` file for the Docker Engine version you want to install. We need to install the following 3 packages: `docker-ce`, `docker-ce-cli` and `containerd.io`. Example:
- docker-ce: https://download.docker.com/linux/ubuntu/dists/bionic/pool/stable/amd64/docker-ce_20.10.7~3-0~ubuntu-bionic_amd64.deb
- docker-ce-cli: https://download.docker.com/linux/ubuntu/dists/bionic/pool/stable/amd64/docker-ce-cli_20.10.7~3-0~ubuntu-bionic_amd64.deb
- containerd.io: https://download.docker.com/linux/ubuntu/dists/bionic/pool/stable/amd64/containerd.io_1.4.6-1_amd64.deb

And install them
```
sudo dpkg -i ./docker-ce_20.10.7~3-0~ubuntu-bionic_amd64.deb ./docker-ce-cli_20.10.7~3-0~ubuntu-bionic_amd64.deb ./containerd.io_1.4.6-1_amd64.deb
```

# Verify that Docker Engine is installed correctly
```
sudo docker run hello-world
```

# Troubleshoot
```
# docker: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?.
# See 'docker run --help'.

sudo service docker start
```