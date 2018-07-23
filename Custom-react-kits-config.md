```js
// react-kits.config.js

module.exports = {
  config(projectConfig) {
    return {
      webpack: {
        base: config => config,
        server: config => config,
        client: config => config
      }
    }
  }
}
```