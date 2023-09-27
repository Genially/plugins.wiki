
# Lifecycle methods

## main.js
```javascript
export default function myPlugin(script, geniallyEngine) {
  script.slide.on("entering", () => {
    console.log("entering slide");
  });
  script.slide.on("entered", () => {
    console.log("entering slide");
  });
  script.slide.on("exiting", () => {
    console.log("exiting slide");
  });
  script.slide.on("exited", () => {
    console.log("exited slide");
  });
}

```

# Changing the opacity from an item

## configSchema
```json
{
  "configSchema": {
    "fields": [
      {
        "type": "itemRef",
        "name": "opacityItem",
        "label": {
          "en": "Item to reduce opacity"
        },
        "accept": [
          "image",
        ],
        "canBeNull": true
      }
    ]
  }
}
```

## main.js

```javascript

script.slide.on("entering", () => {
  const { opacityItem } = script.config;
  opacityItem.opacity = 0.1;
}
```

# Changing a item property on click

## configSchema
```json
{
  "configSchema": {
    "fields": [
      {
        "type": "itemRef",
        "name": "opacityItem",
        "label": {
          "en": "Item to reduce opacity"
        },
        "accept": [
          "image",
        ],
        "canBeNull": true
      }
    ]
  }
}
```

## main.js

```javascript

script.slide.on("entering", () => {
  const { opacityItem } = script.config;

  opacityItem.on('click', () => {
    element.opacity = 0.5;
  });
}
