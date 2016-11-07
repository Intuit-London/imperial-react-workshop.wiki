## Pre-Req
1. `https://github.com/Intuit-London/imperial-react-workshop/wiki/Chapter-03-(Invoice-App---Static-Data)`

## Installing Relay
1. npm install --save-dev babel-relay-plugin
1. npm install --save-dev babel-preset-stage-0
1. npm install --save-dev babel-plugin-transform-class-properties

## Setting up Babel-Relay plugin
1. Download `schema.json` from Graphql server and copy it to `build-utils/schema.json`
` curl -X GET  http://localhost:8080/introspection > /tmp/schema.json`
1. Create `babelRelayPlugin.js` under `build-utils` folder
```javascript
var getbabelRelayPlugin = require('babel-relay-plugin');
var schema = require('./schema.json');
module.exports = getbabelRelayPlugin(schema.data);
``` 
1. Update `.babelrc` file 
```javascript
{
  "presets": [
    "react",
    "es2015",
    "stage-0",
    {
      "plugins": ["./build-utils/babelRelayPlugin"]
    }
  ],
  "plugins":["transform-class-properties"]
}
```
