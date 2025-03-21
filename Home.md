Welcome to the Creating a SOC enviroment!

I'm creating a SOC lab for my company, I've already installed wazuh, integrated with auditd, sysmon, virutotal, yara, fortanalyzer and fortigate, put all of the forgates and serves. Now I have to automate it. So that's my jorney :)).


About the SOAR I'm using: Shuffle

I did the installation form the guide of the documentatio, but had some trouble while using the docker compose, so that's what I did:

![image](https://github.com/user-attachments/assets/6baba5c8-fecf-4221-b01f-2e6b7e0f7139)

The problem is, the yml configuration is wrong, so you to install manually using curl:

sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

and then you can use yamllint to see every mistake your yml came with, mostly is identation and some comments that did not comment. 

yamllint docker-compose.yml


At least for me, the major problem was that I couldn't download docker-compose latest verson nor upgrade to it. 