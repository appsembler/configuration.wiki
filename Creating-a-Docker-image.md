# How to create a Docker edX image

Launch a Docker application droplet on Digital Ocean or use a local Vagrant box (4gb ram recommended)

**Pull the phusion baseimage we base our container on**
```
$ docker pull phusion/baseimage
```

**Clone the configuration repo** 
`$ git clone https://github.com/appsembler/configuration.git -b docker_release ~/configuration`

**Run the image**

`$ docker run -i -t -p :80 -p :18010 -p :18020 -d -v ~/configuration:/configuration phusion/baseimage /sbin/my_init --enable-insecure-key
`

**Find out the ID of the container that you just ran**
```
$ docker ps
```

**Once you have the ID, look for its IP address**

```
$ docker inspect -f "{{ .NetworkSettings.IPAddress }}" <ID>
```

**Now that you have the IP address, you can use SSH to login to the container, or to execute a command inside it**
    
```bash
curl -o ~/insecure_key -fSL https://raw.githubusercontent.com/phusion/baseimage-docker/master/image/services/sshd/keys/insecure_key
chmod 600 ~/insecure_key
#login to the container
ssh -i ~/insecure_key root@<IP address>
```

## Inside the docker container

**Install required base packages**

```
$ apt-get update && apt-get install -y python-dev python-setuptools python-apt gcc && easy_install pip
```

**Install Ansible and its dependencies**

```
$ cd /configuration && pip install -r requirements.txt
```

**Run the playbook**

edX Full

```
$ cd playbooks && ansible-playbook -vv -c local -i "127.0.0.1," docker_full.yml
```

or

edX Lite

```
$ cd playbooks && ansible-playbook -vv -c local -i "127.0.0.1," docker_lite.yml
```

## Creating an image

Since we're not using a Dockerfile, but rather bootstrapping the container with Ansible, we need to commit the Docker container with a few extra parameters in order to create a Docker image.

```
$ docker commit -a "Your Name <your@email.com>" -run '{"Cmd":["/sbin/my_init", "--enable-insecure-key"], "PortSpecs":["80", "18010", "18020"]}' <container_id> appsembler/edx-lite:aspen
```

## Push the image to the Docker Hub

```
$ docker push appsembler/edx-lite:aspen
```