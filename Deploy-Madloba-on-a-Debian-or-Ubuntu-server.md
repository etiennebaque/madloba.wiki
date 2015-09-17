### Prerequisites and get web app on your local machine

1. In order to be able to deploy Madloba, make sure you got the following on your local computer:
    - [Ruby 2.2.2](https://github.com/etiennebaque/madloba/wiki/Install-Ruby-on-your-local-machine)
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
- Ruby 2.2.2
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

9. Time to create an NGinx server block file for your domain. Create a copy of NGinx default server file (replace mydomain.com by whatever domain you plan to use):
    ```
    sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/mydomain.com
    ```

10. Open up the newly created file, and modify the 'server' block of settings, in order to have the following:

		server {
			listen 80 default_server;
			listen [::]:80 default_server ipv6only=on;

			server_name mydomain.com;
			passenger_enabled on;
			rails_env    production;
			root         path_to_my_app/current/public;
			
			# Allowing file upload up to 5MB
			client_max_body_size 5M;

			# redirect server error pages to the static page /50x.html
			error_page   500 502 503 504  /50x.html;
			location = /50x.html {
				root   html;
			}
		}
where:
  - *mydomain.com* is whatever domain name you plan to use on this server.
  - *path_to_my_app* is the path to the deployment folder.

11. After saving these changes, enable your server block by creating a symbolic link to 'sites-enabled' server:
    ```
    sudo ln -s /etc/nginx/sites-available/mydomain.com /etc/nginx/sites-enabled/
    ```

12. If you have not done so in the past, disable the default server block file used as a template (default file):
    ```
    sudo rm /etc/nginx/sites-enabled/default
    ```

13. Open '/etc/nginx/nginx.conf' and make sure the following line is uncommented:
    ```
    server_names_hash_bucket_size 64;
    ```

14. After saving these changes, restart NGinx:
    ```
    sudo service nginx restart
    ```

15. Finally, let's set up some environment variables. From your server, in the folder where you uploaded your scripts, open your 'set_environment_variables.sh' script, and modify the following information:
    - update the 'root_app' variable, replacing *path_to_my_app* by your Madloba folder path.
    - update the SMTP-related variables, with the values of your choice, based on the SMTP settings given by your web hosting provider, or third-party service (Check out ['Setup SMTP on your Madloba website'](https://github.com/etiennebaque/madloba/wiki/Setup-SMTP-on-your-Madloba-website) wiki page for more details).
    - update your Amazon S3 settings: indicate your access key, your secret key, the region you've chosen during Amazon S3 registration, and your S3 bucket name.
    - update the 'notification_sender' variable. The value must be the e-mail address used as when sending messages to users.
    - update the 'error_sender' and 'error_recipient' variables. Respectively, the values should be the e-mail addresses of the notifier and the recipient, should a technical problem occur on Madloba.

16. After updating this script with SMTP information, run it:
    ```
    sh ./set_environment_variables.sh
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

WARNING: on your first deploy, you may encounter a problem as the deployment script is looking to restart delayed_job, which does not exist (yet) on your server. 

That's ok, proceed to the 3 first steps (out of the 4) described in the next section ("Last steps"), then try to redeploy again. 
After redeployment, restart your app.

Sorry for this confusion, we'll work to fix this problem as soon as possible.
(end of the warning :) )

When everything goes well, your app will be deployed in your 'releases' folder on your server, and a 'current' soft link will be automatically created to it.

### Last steps

A few config step to perform, and you're all set!

1. Let's create a secret key for your application. In your scripts folder, replace <path_to_my_app> by your Madloba application path in 'create_secret_key.sh'. Save this change, then run the script.
	```
	sh ./create_secret_key.sh
	```

2. We now need to migrate your database:
cd onto the root of your deployed web app (into the current folder), and run the following:
    ```
    RAILS_ENV=production bundle exec rake db:setup
    ```

3. Generate the delayed_job binary, and start off delayed_job.
    ```
    RAILS_ENV=production bundle exec rails generate delayed_job
    ```
After doing this, you may need to redeploy from your local machine, just to restart delayed_job via Capistrano.

4. From your app root, restart your app:
    ```
    touch ./tmp/restart.txt
    ```

### That's it!

Congratulations, your Madloba website has been deployed onto your server. 

Open your browser and go to the url your specified in your Nginx config file. You should now be able to see the app setup screen, for to get some application-related settings going (the name of your website, app admin user, your city...)

Enjoy!
