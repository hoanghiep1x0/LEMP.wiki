Noaman edited this page on May 4, 2022 · [1 revision](https://github.com/noamanahmed/LEMP/wiki/Node/_history)

### Creating your NodeJS Site (Reverse Proxy Site)
We are creating NodeJS application using this flow.

* We hanlde SSL termination and requests using nginx
* Nodejs listens to 127.0.0.1 with a specific port
* Nginx reverse proxies requests to NodeJS app
* Systemd handles running the node js and restart it in reboots

When creating a node site you need to pass the username,domain and the port for nginx to reverse proxy the requests too. The nginx is naive in a sense that it itself cannot figure out which port your node js app it listening to.

You need to pass an optional --mysql or --postgres flag to generate RDBMS credentials as mongodb even though is installed but still hasn't been integerated yet.

```
create-site-node -u your_first_name -d my_site.com --port 11000
```

Once you have run the command and site has been succesfully setup, you need to manually setup .env file for NodeJS to listen to that specific port. In the example command the NodeJS app needs to listen to 11000 port.

### Changing Node Version

By defauly, the system installs node using NVM(Node version manager) and it installs the latest,stable version of node.

At the time of writing this document, the latest node version is 18.

If your app doesn't work with the latest version of node, run the following command to switch node version.

```
toggle-node -u $username -n $version
```

If you have already setup your node app using npm install and npm run build, the please remove node_modules from the www/ folder and re run the steps required to build the app. These steps would obviously very from app to app.

### Known Issues
If you SSH connections gets killed when changing the node js version then its OKAY!. The script designed to change the node js version kills the SSH connection so that you can re-establish the connection with the new version configured in that terminal.

### Work In Progress
MongoDB user and collection creations
MongoDB user and collection deletion on delete-site
WebUI to manage MongoDB collections