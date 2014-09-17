# How to create a Docker edX image

1. Launch a Docker application droplet on DO or use a local Vagrant box (2gb ram recommended)
2. Pull the phusion baseimage we base our container on: `docker pull phusion/baseimage`
3. Clone the configuration repo: git clone https://github.com/edx/configuration.git -b release ~/configuration
4. Run the image: docker run -i -t -v ~/configuration:/configuration phusion/baseimage /bin/bash

## Inside the docker container

5. apt-get update && apt-get install -y python-dev python-setuptools gcc && easy_install pip
6. cd ~/configuration && pip install -r requirements.txt
