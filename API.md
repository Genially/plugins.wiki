Your plugin class receives two elements on the constructor: the raw configuration object and an instance of a GeniallyEngine.

Here are some relevant methods:

## `setInterval` | `clearInterval` | `setTimeout` | `clearTimeout`

You should use these methods instead of the global ones, on a restricted environments these are guaranteed to work. Check out [[Limitations|Limitations]].

## `storage`

Is a layer on top of the browser's localStorage, you can save and later consult a value.

This is a object with two methods:

### setItem(key:string, value: string)
With this method you can save value in the storage for use later.

`geniallyEngine.setItem('someKey', 'someValue');`

### getItem(key:string): string
Return the value of key in storage

`geniallyEngine.setItem('someKey'); // return "someValue"`

## runAction(interactivityAction: InteractivityActionSnapshotOut, itemId?: string)
With this method you can run an interactivity, this interactivity is previous configured on editor and save in the configuration of script.

```
const { someAction } = script.config.someAction;
geniallyEngine.runAction(someAction);
```

## playAudio(audioParams: {
    playMode?: PlayAudioModeValue;
    source: string;
    loop?: boolean;
    initialTime?: number;
    endTime?: number;
  })
