# How to create a Docker edX image

1. Launch a Docker application droplet on Digital Ocean or use a local Vagrant box (4gb ram recommended)

2. Pull the phusion baseimage we base our container on: 

```
$ docker pull phusion/baseimage
```

3. Clone the configuration repo 

```
$ git clone https://github.com/appsembler/configuration.git -b docker_release ~/configuration`
```

4. Run the image

```
$ docker run -i -t -d -v ~/configuration:/configuration phusion/baseimage /sbin/my_init --enable-insecure-key
```

5. Find out the ID of the container that you just ran 

```
$ docker ps
```

6. Once you have the ID, look for its IP address with

```
$ docker inspect -f "{{ .NetworkSettings.IPAddress }}" <ID>
```

7. Now that you have the IP address, you can use SSH to login to the container, or to execute a command inside it:
    
```bash
curl -o insecure_key -fSL https://github.com/phusion/baseimage-docker/raw/master/image/insecure_key
chmod 600 insecure_key
#login to the container
ssh -i insecure_key root@<IP address>
```

## Inside the docker container

1. Install required base packages

```
$ apt-get update && apt-get install -y python-dev python-setuptools python-apt gcc && easy_install pip
```

2. Install ansible and its dependencies

```
$ cd /configuration && pip install -r requirements.txt
```

3. Run the playbook

```
$ cd playbooks && ansible-playbook -vv -c local -i "127.0.0.1," docker_full.yml
```

or

```
$ cd playbooks && ansible-playbook -vv -c local -i "127.0.0.1," docker_lite.yml
```
