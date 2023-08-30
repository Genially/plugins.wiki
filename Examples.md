
# Lifecycle methods

## main.js
```javascript
export default class MyPlugin {
  constructor(script, engine) {
    this.script = script;
    this.geniallyEngine = engine;
  }

  onEnteringSlide() {
    console.log('onEnteringSlide');
  }

  onEnteredSlide() {
    console.log('onEnteredSlide');
  }

  onExitingSlide() {
    console.log('onExitingSlide');
  }

  onLoad() {
    console.log('onLoad');
  }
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

onSlideEntered() {
  const { opacityItem } = this.script.config;
  const element = this.geniallyEngine.resolveItemRef(opacityItem);

  element.opacity = 0.1;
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

onSlideEntered() {
  const { opacityItem } = this.script.config;
  const element = this.geniallyEngine.resolveItemRef(opacityItem);

  this.geniallyEngine.addEventListener(element.id, 'click', () => {
    element.opacity = 0.5;
  });
}
