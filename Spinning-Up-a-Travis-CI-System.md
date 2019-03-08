Courtesy of: [John MacGregor](https://github.com/jmacgregor-accenture)


## PREREQ

Travis-CI account creation/Setup (whole ‘other item)

Create project repo you can edit/monitor build status

### Setting up build-window
Clone/Fork from https://github.com/rouanw/build-window


### IN ROOT DIRECTORY
If have not installed ruby via homebrew, install it now

	**REASON:** the built in ruby directory (/usr/local/lib/) is not accessible for installing whatnot
	Using home-brew will install in the separate directory with no worries

Install bundle ($ sudo gem install -n /usr/local/bin bundle)

Install smashing ($ sudo gem install -n /usr/local/bin smashing)

### IN BUILD-WINDOW DIRECTORY
$ bundle install

Open config/builds.json

Replace the default json with the following

`{`

  `"builds": [`

    {"id": “{YourTravisAccountName}/{YourRepoName}”, "server": "Travis"},

    {"id": “{YourTravisAccountName}/{YourRepoName}”, "server": "Travis"}

  `]`

`}`

**One json object in the “builds” array per repo you want to track**

`$ smashing start` to start a thin web server for local run

Navigate a browser to http://localhost:3030/builds

`Crtl-C` to close thin server

`$ ps ax | grep thin `

### Deploying to Heroku app

Heroku Account Setup

Heroku App Creation

Heroku tools installation

Commit updated builds.config

### IN BUILD-WINDOW DIRECTORY

`heroku git:remote -a test-radiator`

`$ git push heroku master`

click through to your app