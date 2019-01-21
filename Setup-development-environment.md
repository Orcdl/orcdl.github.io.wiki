This guide show you how to setup development environment for Cognito (CEMS) project (MacOS X only). 

# Content

* [Setup environment](#setup-environment)
  * [Prerequisites](#prerequisites)
  * [Sublime Text](#sublime-text)
  * [Configure GIT](#configure-git)
  * [Generate SSH key](#generate-ssh-key)
  * [Ruby, Rails and all dependencies](#ruby-rails-adn-all-dependencies)
  * [PostgreSQL](#postgresql)
  * [Redis](#redis)
  * [Elastic Search](#elastic-search)
* [Migrate database](#migrate-database)
* [Run on localhost](#run-on-localhost)
* [References](#references)

# Setup environment

## Prerequisites

You have to have [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12) installed, and proceeded with the following commands

    sudo xcodebuild -license
    sudo xcode-select --install

Install homebrew

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Install [iTerm](https://www.iterm2.com/) with [zsh](https://github.com/robbyrussell/oh-my-zsh) and [z commands](https://github.com/rupa/z)

    brew install zsh
    brew install z
    chsh -s /usr/local/bin/zsh

Then restart.

## Sublime Text

    Download and install [ublime Text 3](http://www.sublimetext.com/3) and [ackage Control](https://packagecontrol.io/installation).

Run this command to create alias

    ln -s "/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" /usr/local/bin/subl

### Packages

Then, install the following packages: 
 * DocBlockr
 * Emmet
 * SublimeLinter
 * BracketHighligter
 * Rspec
 * Guard
 * SideBarEnhancements
 * Haml
 * SCSS Snippets
 * SASS Snippets
 * Coffeescript
 * Solarized Color Scheme
 * Autocomplete
 * Color Highlighter
 * IcedCoffeeScript
 * RuboCop
 * Ruby Slim

### Customize SublimeText

Go to Sublime Text > Preferences > Settings (User) and paste the following:

    {
      "auto_complete": true,
      "auto_complete_commit_on_tab": true,
      "copy_with_empty_selection": true,
      "default_initial": "~/",
      "ensure_newline_at_eof_on_save": true,
      "font_size": 12,
      "ignored_packages":
      [
        "Markdown",
        "Vintage"
      ],
      "index_files": true,
      "rulers":
      [
        100
      ],
      "tab_size": 2,
      "translate_tabs_to_spaces": true,
      "trim_trailing_white_space_on_save": true,
      "word_separators": "./\\()\"'-:,.;<>~@#$%^&*|+=[]{}`~"
    }

## Configure GIT

    git config --global color.ui true
    git config --global user.name "YOUR NAME"
    git config --global user.email "YOUR@EMAIL.com"

## Generate SSH key

    ssh-keygen -t rsa -C "YOUR@EMAIL.com"

## Ruby, Rails and all dependencies

Install RVM with stable Ruby

    curl -sSL https://get.rvm.io | bash -s stable --ruby

Verify install
  
    rvm --version

Install a specific Ruby version

    rvm install 2.0.0
    rvm use 2.0.0 --default        

Run the following command to not install gem document

    echo "gem: --no-ri --no-rdoc" > ~/.gemrc

Install bundler, rails gem

    gem install bundler
    gem install rails

## PostgreSQL

    brew update
    brew install postgres
    postgres -D /usr/local/var/postgres

To start PostgreSQL at startup

    cp /usr/local/Cellar/postgresql/9.0.1/org.postgresql.postgres.plist ~/Library/LaunchAgents
    launchctl load -w ~/Library/LaunchAgents/org.postgresql.postgres.plist

To create a new database

    psql postgres
    postgres=# CREATE ROLE <role_name> WITH LOGIN PASSWORD '<password>';
    postgres=# CREATE DATABASE <database_name> OWNER <role_name>;

## Redis

    brew install redis

To start Redis at startup (not recommend)

    ln -sfv /usr/local/opt/redis/*.plist ~/Library/LaunchAgents

Run redis with configuration file

    redis-server /usr/local/etc/redis.conf

## Elastic Search

    brew install elasticsearch 

Verify if install successfully

    brew info elasticsearch

To have launchd start elasticsearch at login:

    ln -sfv /usr/local/opt/elasticsearch/*.plist ~/Library/LaunchAgents

Then to load elasticsearch now:

    launchctl load ~/Library/LaunchAgents/homebrew.mxcl.elasticsearch.plist

Or, if you don't want/need launchctl, you can just run:

    elasticsearch --config=/usr/local/opt/elasticsearch/config/elasticsearch.yml

# Migrate database

    pgsql -h 127.0.0.1 -u <username> -f <cems_dump.sql> 

# Run on localhost

## Clone project

    git clone git@github.com:buihaian/cems.git

## Install necessary gems

    cd cems-ror
    bundle install

## Re-index

    rake es:reset[:all]

## To re-index on a specific tenant:

    rake es:reset[:<tenant_name>]

## Run sidekiq (if need to debug send email, auto task)

    sidekiq -q automation_task, -q default, -q mailer

## Run rails app

    rails s

Open a browser window and navigate to http://localhost:3000

# References

 * [Setup development environment for RoR](https://github.com/hoahm/handy-guide/blob/master/ror/setup_development_environment_for_ror_mac_osx.md)