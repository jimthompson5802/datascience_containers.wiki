## Usage Notes

`start_dss`, `stop_dss` and `launch_dss` can be used on both MacOS and AWS ec2 instance.

`start_kub`, `stop_kub` and `launch_kub` limited to only my MacOS.


## Set up Instructions

optional script file `set_env_variables` used to set environment variables required by each services.  This file is located in the same directory as the docker-compose.yml for each service. Current use of this script file is to set login credentials for the data science stack.  Specific environment variables are stack specific.  Example syntax,
```
# set required environment variables
export ENV_VARIABLE=the_value
```

Note: [File permissions are handled differently](https://github.com/jimthompson5802/datascience_containers/wiki/File-Permission-Issues-With-Containers-on-MacOS-vs-Linux) when a container is running on MacOS vs Linux.

## Setup for running on AWS

Set up [foxy-proxy in Chrome browser](https://github.com/jimthompson5802/datascience_containers/blob/master/proxy_config/foxyproxy-settings.xml) to allow browser connections to containers running in AWS.  Use dynamic port forwarding in ssh session to AWS ec2 instance.

### Non-Deep Learning AMI
Launch ec2 instance with AWS Linux (not Linux 2 at this time, missing yum install for docker)

Login into ec2 instance as ec2-user and execute following commands:
```
# apply latest patches
sudo yum update -y 

# install required packages
sudo yum install -y git \
   jq \
   docker

# install docker-compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m)" \
     -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# get docker container specifications
git clone https://github.com/jimthompson5802/datascience_containers.git

# start docker service
sudo service docker start

# add docker group to ec2-user
sudo usermod -a -G docker ec2-user

# reboot to allow docker group change to take effect
sudo reboot 

```

### Deep Learning AMI

Deep Learning Base AMI (Amazon Linux) Version 12.0 (ami-094a8df7b15678100)
https://aws.amazon.com/machine-learning/amis/.  Version 12 of AMI has `docker` and `nvidia-docker2` pre-installed.

Change docker runtime option to `nvidia` by adding `"default-runtime": "nvidia"` to top-level of configuration file `/etc/docker/daemon.json`.  Then restart the `docker` service and install `docker-compose`:

```
# restart docker service to pick-up new runtime specification
sudo service docker restart

# install docker-compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m)" \
     -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

Clone GitHub repo with docker containers: 
```
git clone https://github.com/jimthompson5802/datascience_containers.git
```
After cloning repo setup `set_env_variables` scripts as needed for the data science containers.

After set up, create directory or git clone source code for data science experiments.  Use `start_dss`, 'stop_dss` and `launch_dss` to start, stop and provide information to connect to container.