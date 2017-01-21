# Description
Programmatic Identifiers (ProgId) allows you to define the context menu and actions for one or more file types. Your application may have many of these installed into the registry if you require many different context menus for different file types.

More: [Programmatic Identifiers](https://msdn.microsoft.com/en-us/library/windows/desktop/cc144152(v=vs.85).aspx)

# Example
The following example creates a programmatic identifier associated with the **.appext** file extension for an example application using [Squirrel](https://github.com/Squirrel/Squirrel.Windows). Files with this extensions will have also have a file icon **myicon.ico**.
```javascript
new ProgId({
    description: 'My Application File',
    friendlyAppName: true,
    squirrel: true,
    icon: 'myicon.ico',
    extensions: ['appext']
})
```

# Options
###```description``` (string), _optional_
A string used to describe which file type the programmatic identifier will handle. Examples of this can be _Music File_, _Text File_, _Image File_. 

###```appName``` (string), _optional_, default: ```app.getName()```
The name of your application. When not specified this will default to the name of your Electron application. This is used in conjunction with the ```progExt``` to generate an unique ID for the programmatic identifier to register into the registry. It is advised to keep this to its default value.

###```progExt``` (string), _optional_
Used to create unique IDs for programmatic identifiers by appending it to the ```appName```. Must be different for every programmatic identifier you register. The value should be something meaningful to the programmatic identifier you are about to create like: _Text_, _Image_ or _Archive_. If your programmatic identifier only handles a single file type simply name this after the extension like: _jpg_, _wav_ or _dat_. The ID is constructed like _```appName```.```progExt```_

More : [ProgID](https://msdn.microsoft.com/en-us/library/windows/desktop/dd542719(v=vs.85).aspx)

###``````