#!/bin/bash -x

# example of using arguments to a script
sudo apt install git
git clone https://github.com/574BandOfBrothers/memoriae-api
cd ./memoriae-api
cp ./src/config/environments/environments.json.example development.json
cp ./src/config/environments/environments.json.example test.json
cp ./src/config/environments/environments.json.example production.json
sudo apt install curl
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt install npm
npm install nodemon --save
sudo apt install docker-compose
docker-compose build
CurrentUser="$(whoami)"
sudo groupadd docker
sudo usermod -aG docker $CurrentUser
kill $(lsof -t -i:8080)
sudo docker-compose up
