
# Lifecycle methods

## main.js
```javascript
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
  const element = findElementsByTag('opacityItem');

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
  const element = findElementsByTag('opacityItem');

  this.geniallyEngine.addEventListener(element.id, 'click', () => {
    element.opacity = 0.5;
  });
}
