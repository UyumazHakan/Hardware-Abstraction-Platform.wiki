- `git clone https://github.com/UyumazHakan/Hardware-Abstraction-Platform.git`
- `cd Hardware-Abstraction-Platform/`
- You need to install forever package, if you want to run modules in the background `npm install forever -g`

#### How to Setup MongoDB
- See [MongoDB installation instructions](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)


#### How to Setup Backend Module
- `cd server`
- `npm install`
- `node server.js` or `forever start server.js` to run in the background. See [forever package](https://www.npmjs.com/package/forever)

#### How to Setup Frontend Module
- `cd client`
- `npm install`
- `npm start` or `forever start -c "npm start" ./`
- navigate to `<ip_address_of_server>:3001`
