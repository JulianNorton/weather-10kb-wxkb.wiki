Weather-10kb is a node application, so as long as node is installed on the server it can run.

This documentation really sucks, but here is a brief overview of the commands to get set-up:

1. clone the repo
1. `sudo apt-get install forever`
1. cd into the repo and `sudo npm install`
1. Run the application!
`OPBEAT_SECRET_TOKEN=xxxx OPBEAT_ORGANIZATION_ID=xxxx OPBEAT_APP_ID=xxxx DARK_SKY_API_KEY=xxxx GOOGLE_API_KEY=xxxx forever start index.js`


