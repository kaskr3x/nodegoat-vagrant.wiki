## Local deployment 
***
1. `cd` to whichever directory you cloned this repo to
2. Get your vagrant box up: `vagrant up` 
3. SSH into your machine to make the required configurations: `vagrant ssh`
4. To ensure all changes have been applied: `vagrant reload`
5. Start mongodb service: `sudo service mongod start`
6. Start your site within your machine: `npm start` (remember to SSH in first!)
7. If done correctly, you'll be able to access NodeGoat at `10.19.17.12:4000` on your local machine

***
## Deploying it elsewhere

_Tested on GCP_

8. `nano config/env/all.js` and edit following parameters as such:
*  port: process.env.PORT || 80
*  hostName: x
_with x being the external IP address of the VM_