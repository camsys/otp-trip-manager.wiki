## Prerequisites
+ git
+ postgres
+ postgis
+ nodejs (optional)

Install all of your prequisites using [homebrew](http://brew.sh/)
```
brew install git postgres postgis redis phantomjs
```

You can optionally download and install [nodejs](https://nodejs.org/en/download/)

## Install Ruby
Install rbenv
```
brew install rbenv ruby-build
```

Add rbenv to bash so that it loads every time you open a terminal
```
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
source ~/.bash_profile
```

Install Ruby
```
rbenv install 2.1.7
rbenv global 2.1.7
ruby -v
```

## Install Postgres
Log into Postgres
```
psql postgres
```

Once you're logged in, create the one click databases
```
create database oneclick;
create database oneclick_test;
```

Finally exit Postgres
```
\q
```

## Setup Ruby Project

Create a directory to store the Oneclick project
```
sudo mkdir /var/1-click
```

Give your account ownership of the directory
```
chown <your_user_name> /var/1-click
```

Navigate to the directory
```
cd /var/1-click
```

Clone the oneclick git project into the directory
```
git clone https://github.com/camsys/oneclick.git
```

## Install Project Gems
Navigate to the oneclick project folder
```
cd /var/1-click/oneclick
```

Install the project gems
```
gem install bundler
bundle install
```

## Setup Project Database
Make a copy of the database.yml file
```
cp /var/1-click/oneclick/config/database.yml.travis /var/1-click/oneclick/config/database.yml
```

Open the database.yml file with your favorite text editor and confirm it has a “development” profile. Also make sure the profile contains the appropriate connection information. Please note that if you install Postgres using homebrew, your database username is likely your current account username.
```
nano /var/1-click/oneclick/config/database.yml
```

Populate the database with seed data
```
rake db:setup
```


## Start the Project
Start oneclick
```
rails s
```

Go to [http://localhost:3000](http://localhost:3000)

## Troubleshooting

If the bundle install process displays an openssl error when attempting to install the eventmachine gem, try installing it manually using the command below and then re-running bundle install
```
cd /var/1-click/oneclick
bundle config build.eventmachine --with-cppflags=-I$(brew --prefix openssl)/include
bundle install
```

If the bundle install process displays an openssl error when attempting to install the puma gem, try installing it manually using the command below and then re-running bundle install
```
cd /var/1-click/oneclick
bundle config build.puma --with-cppflags=-I$(brew --prefix openssl)/include
bundle install
```