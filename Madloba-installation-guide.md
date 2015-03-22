This wiki article presents 2 different ways to get your Madloba instance up and running. Follow the steps below to deploy your Madloba instance on:
- [a Debian or Ubuntu server](https://github.com/etiennebaque/madloba/wiki/Madloba-installation-guide#deploy-madloba-on-a-debianubuntu-server)
- [Heroku](https://github.com/etiennebaque/madloba/wiki/Madloba-installation-guide#deploy-madloba-on-heroku)

## Deploy Madloba on a Debian/Ubuntu server

### Prerequisites and get web app on your local machine

1. In order to be able to deploy Madloba, make sure you got the following on your local computer:
    - [Ruby 2.1.2](https://github.com/etiennebaque/madloba/wiki/Install-Ruby-on-your-local-machine)
    - [Git](https://github.com/etiennebaque/madloba/wiki/Install-Git-on-your-local-machine)

2. If you don't have these gems yet, install Bundler and Rails on your local machine.
	```
	gem install bundler
	gem install rails
	```
3. Clone Madloba (from the initial master branch, or any fork of your choice). For example:
	```
	git clone git@github.com:etiennebaque/madloba.git
	```

4. Once cloned, copy your installer scripts, from /lib/scripts/debian onto your server where Madloba will be deployed, in a folder called 'madloba_scripts' for example.
	```
	cd madloba && scp -r ./lib/scripts/debian server_username@server_hostname:~/madloba_scripts
	```

### Installers

This section goes over some scripts to execute on your server, to help you to get what's needed to run Madloba. This includes:
- rbenv
- Ruby 2.1.2
- Postgresql 9.3
- Nginx

Feel free to have a look in details at the scripts, and execute whatever is needed from them, if your server already meets some requirements. Here's the order of the scripts you need to run:

1. Update your packages and install rbenv
    ```
    sh ./update_packages_and_install_rbenv.sh 
    ```

2. Reload your shell
    ```
    exec $SHELL
    ```

3. Install Ruby
    ```
    sh ./install_ruby.sh
    ```

4. Install NGinx
    ```
    sh ./install_nginx.sh
    ```

5. Install Postgres
    ```
    sh ./install_postgresql.sh
    ```

6. Create a Postgresql user (role)
    ```
    sudo su - postgres	  
    createuser --pwprompt --createdb <username>
    exit
    ```
where '<username>' is the new Postgres user (role).
After creation of this new user you might need to [update the pg_hba.conf file](http://www.postgresql.org/docs/9.3/static/auth-pg-hba-conf.html) (to manage authentication).

7. In 'init_madloba.sh', modify the 'path_to_app' variable: write the full path of where your Madloba app will be deployed. After saving the changes, run this script:
    ```
    sh ./init_madloba.sh
    ```

8. Once you ran this last script, go to into your newly created folder ('path_to_app'), then open /shared/config/database.yml.
Update the following values, with your database credentials, in the 'production' node:
    ```
    database: <name of your future database - you don't have to create it manually>
    username: <your Postgres username you created a few step above>
    password: <the password assigned to that Postgres user>
    ```

9. Update the NGinx config file. Open up /etc/nginx/sites-enabled/default, and modify the 'server' block of settings, in order to have the following:

		server {
			listen 80 default_server;
			listen [::]:80 default_server ipv6only=on;

			server_name mydomain.com;
			passenger_enabled on;
			rails_env    production;
			root         path_to_my_app/current/public;

			# redirect server error pages to the static page /50x.html
			error_page   500 502 503 504  /50x.html;
			location = /50x.html {
				root   html;
			}
		}
where:
  - *mydomain.com* is whatever domain name you may have on this server.
  - *path_to_my_app* is the path to the deployment folder.

10. After saving these changes, restart NGinx:
    ```
    sudo service nginx restart
    ```

### Deployment

It's now time to get your deployment ready, from your local machine.

Before modifying some config files in your application, make sure you can [connect to your server via SSH keys](http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id/).

1. In your Madloba app, in your config folder, make a copy of deploy.rb.sample in this same folder and name it deploy.rb. Once this is done, open deploy.rb and modify the following lines:
	```
	set :application, 'my_app'
	set :deploy_to, 'path_to_my_app'
	```
	Replace *my_app* by the name of the folder you created on your server (see previous step), and *path_to_my_app* by the absolute path of this newly created folder.

2. In config/deploy folder, make a copy of production.rb.sample in the same folder and name it production.rb. Once this is done, modify the following lines of production.rb:
	```
	server 'server_ip', user: 'username', roles: %w{web app}
	set :shared_path, 'path_to_my_app/shared'
	```
Replace *server_ip*, *username* and *path_to_my_app* by the appropriate information.

3. Time to deploy! Go to the root level of your Madloba project, and run:
	```
	bundle exec cap production deploy
	```

If everything goes well, your app will be deployed in your 'releases' folder on your server, and a 'current' soft link will be automatically created to it.

### Last steps

A few config step to perform, and you're all set!

1. Let's set up SMTP parameters, so that your app can send e-mails to users. From your server, in the folder where you uploaded your scripts, open your 'set_environment_variables.sh' script, and modify the following information:
    - update the 'root_app' variable, replacing *path_to_my_app* by your Madloba folder path.
    - update the SMTP-related variables, with the values of your choice, based on the SMTP settings given by your web hosting provider, or third-party service (Check out ['Setup SMTP on your Madloba website'](https://github.com/etiennebaque/madloba/wiki/Setup-SMTP-on-your-Madloba-website) wiki page for more details).
    - update your Amazon S3 settings: indicate your access key, your secret key, the region you've chosen during Amazon S3 registration, and your S3 bucket name.
    - update the 'notification_sender' variable. The value must be the e-mail address used as when sending messages to users.
    - update the 'error_sender' and 'error_recipient' variables. Respectively, the values should be the e-mail addresses of the notifier and the recipient, should a technical problem occur on Madloba.

2. After updating this script with SMTP information, run it:
    ```
    sh ./set_environment_variables.sh
    ```

3. Let's migrate your DB:
cd onto the root of your deployed web app (<path_to_your_app>/current), and run the following:
    ```
    RAILS_ENV=production bundle exec rake db:setup
    ```
    
4. From your app root, restart your app:
    ```
    touch ./tmp/restart.txt
    ```

### That's it!

Congratulations, your Madloba website has been deployed onto your server. 

Open your browser and go to the url your specified in your Nginx config file. You should now be able to see the app setup screen, for to get some application-related settings going (the name of your website, app admin user, your city...)

Enjoy!


## Deploy Madloba on Heroku

Out of the 2 ways detailed in this article, deploying Madloba on Heroku is the most straight-forward. After getting your local machine set up and creating an account on Heroku, you'll have your app deployed within minutes.

### Prerequisites and get web app on your local computer

1. In order to be able to deploy Madloba, make sure you got the following on your local computer:
    - [Ruby 2.1.2](https://github.com/etiennebaque/madloba/wiki/Install-Ruby-on-your-local-machine)
    - [Git](https://github.com/etiennebaque/madloba/wiki/Install-Git-on-your-local-machine)

2. If you don't have them set up globally on your local machine, install Rails and Bundler, by running the following scripts:
	```
	gem install bundler
	gem install rails
	```

3. Create an account on [Heroku](https://www.heroku.com), if you don't have one yet. Then install the [Heroku Toolbelt](https://toolbelt.heroku.com/) onto your local machine.

4. Clone the Madloba application from Github (from the initial master branch, or from any fork of your choice). For example:
	```
	git clone git@github.com:etiennebaque/madloba.git
	```

5. Once cloned, cd into your local 'madloba' project:
	```
	cd madloba
	```

### Deploy application to Heroku

Let's deploy the app onto your Heroku instance!

1. From the root of your project, login to your Heroku account you created earlier. If it is the first time you login, you might be asked to generate SSH keys, and to have them uploaded onto your Heroku account. Just follow the different steps:
	```
	heroku login
	```

2. Once the authentication is successful, run the following command, to create a new app (container) on Heroku. By doing so, the root url of your app will be created:
	```
	heroku create
	```

3. Push Madloba to Heroku, with the following command:
	```
	git push heroku master
	```

4. From the root of your Madloba web application, open ./lib/scripts/heroku/set_environment_variables.sh, and update the following information:
    - update the 'root_app' variable, replacing *path_to_my_app* by your absolute root path of your current folder (ie Madloba web application).
    - update the 'smtp_host' variable by your Heroku domain name (or your specific domain name attached to it). To know your Heroku domain name, type the following command from the root of your Madloba web application (it'll show something like '_adjective-noun-number.heroku.com_'):
        ```
        heroku domains
        ```
    - update the other SMTP-related variables, with the values of your choice, based on the SMTP settings given by a web hosting provider or by a third-party service (Check out ['Setup SMTP on your Madloba website'](https://github.com/etiennebaque/madloba/wiki/Setup-SMTP-on-your-Madloba-website) wiki page for more details).
    - update your Amazon S3 settings: indicate your access key, your secret key, the region you've chosen during Amazon S3 registration, and your S3 bucket name.
    - update the 'notification_sender' variable. The value must be the e-mail address used as the sender when sending messages to users.
    - update the 'error_sender' and 'error_recipient' variables. Respectively, the values should be the e-mail addresses of the notifier and the recipient, should a technical problem occur on Madloba.

5. After updating set_environment_variables.sh, run this script to set some environment variables on Heroku:
	```
	sh ./lib/scripts/heroku/set_environment_variables.sh
	```

6. Migrate and initialize your database to Heroku, by running the following commands:
	```
	heroku run rake db:migrate
	heroku run rake db:seed
	```

7. Scale your web app (default number of dynos: 1)
	```
	heroku ps:scale web=1
	```

### That's it!

Congratulations! Your Madloba website is now fully deployed on Heroku.

If you're not sure what the main url of your website is, type the following command from your Madloba root folder. It will open automatically your website on your default browser:
```
heroku open
```

Enjoy!
