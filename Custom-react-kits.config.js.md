```js
// react-kits.config.js

export function config(projectConfig) {
  return {
    webpack: {
      base: config => config,
      server: config => config,
      client: config => config
    }
  }
}

```