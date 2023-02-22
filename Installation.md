Noaman edited this page on Dec 16, 2022 · [5 revisions](https://github.com/noamanahmed/LEMP/wiki/Installation/_history)

Installation Steps

```
sudo apt-get update
```

```
sudo apt-get install screen git -y
```

```
screen -S installer
```

Clone the repo at the specified path (The path is important!)

```
sudo git clone https://gitlab.com/noamanahmed/lemp /opt/lemp
```

Edit the install.sh script.

```
nano /opt/lemp/install.sh
```


Add your public key here. This step is must as in future you might loose access to your VM if you are accessing it using password based authentication as I will be soon disabling it and root login by default.

```
nano /opt/lemp/templates/ssh/.ssh/authorized_keys
nano /opt/lemp/templates/jailed_ssh/.ssh/authorized_keys
```

Example  public key  with ssh
```
sudo ssh-keygen
```
The output will look like this
```
root@vultr:~# sudo ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):[[ENTER_PASSWORD]]
Enter same passphrase again: [[COMFIRM_PASSWORD]]
Your identification has been saved in /root/.ssh/id_rsa
Your public key has been saved in /root/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:+XYdy6B3YqutX2mNK2X1wi5oijOrIu9ysA56bazo740 root@vultr
```
The command below will copy it to the file
```
touch /opt/lemp/templates/ssh/.ssh/authorized_keys
touch /opt/lemp/templates/jailed_ssh/.ssh/authorized_keys

echo $(cat /root/.ssh/id_rsa.pub) >> /opt/lemp/templates/ssh/.ssh/authorized_keys
echo $(cat /root/.ssh/id_rsa.pub) >> /opt/lemp/templates/jailed_ssh/.ssh/authorized_keys
```

If you don't want to add your public key then you MUST remove my public key as it is currently in this repo. Its better to empty the files using this command
```
rm /opt/lemp/templates/ssh/.ssh/authorized_keys
rm /opt/lemp/templates/jailed_ssh/.ssh/authorized_keys
touch /opt/lemp/templates/ssh/.ssh/authorized_keys
touch /opt/lemp/templates/jailed_ssh/.ssh/authorized_keys
```

When done with the configuration run the installer.Change the user_login  and passwod_login and  example.com according to your settings.

Login ssh using port 6000 not 22 after install.

```
/opt/lemp/install.sh -u user_login -h example.com -p passwod_login;
```

It generally took a 15-60 minute installation time with a 1GB vultr (15 minutes).

**Hãy chắc chắn rằng trình cài đặt đã hoàn tất để tránh bất kỳ trục trặc nào.**

```
source ~/.bashrc
```

## Read Me before Quick Start!

* `exit/logout` and login again. If you are logging in again, then make sure you are using the correct SSH port which is NOT 22 but would have been changed to 6000.
The installer outputs a log file location in /tmp path. Its best to review it and see if everything went well
All most all of the sites (PHP,Python,NodeJS etc) comes with a basic setup to make sure everyhing went well