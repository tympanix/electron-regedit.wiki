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

###```friendlyAppName```, (string or bool), _optional_
Provides a way to get a localizable name to display for an application. By default this name will be taken from the name of the executable. This name will show up in the _Open with..._ context menu when choosing your application. If set to ```true``` the value will be taken from ```app.getName()``` which is the name of your Electron application. You will only need to change this if you need to set your application name dynamically or have another good reason to deviate from your default executable name. 

###```hive```, (string), _optional_, default: ```Registry.HKCU```
Used to change the hive in the windows registry in which the programmatic identifier is installed into. This defaults to the ```Registry.HKCU```constant from the [winreg](https://www.npmjs.com/package/winreg) package corresponding to ```HKEY_CURRENT_USER```. Changing the value to ```Registry.HKLM``` will install the programmatic identifier for the whole machine instead of a single user. This is however disadvised by windows guidelines why you should have a very good reason to change this.

###```squirrel```, (bool), default: ```false```
Not part of the windows registry but merely a helping option to ease the use for applications using the [Squirrel](https://github.com/Squirrel/Squirrel.Windows) framework. Settings this to ```true``` will execute the Squirrel executable instead and call it with the ```--process-start-args``` argument when executing commands. If you are using Squirrel this is a set it and forget it option.

###```icon```, (string)
This will set the icon to use for files associated with the programmatic identifier. If the path is relative it will be relative to the path of your executable. The path can point to an ```.ico``` file, another ```.exe``` file to get the icon from or a ```.dll``` file (advanced). If this is not set, the icon for your application executable will be used to display file icons.

###```shell```, (```ShellOption``` array), default: ```[new ShellOption({})]```
An array of the different actions in the context menu. This is shown when right clicking a file where this programmatic identifier is associated. See the documentation for ```ShellOption``` for more information. By default a single action will be displayed, namely the ```ShellOption``` without any options specified. This will show the classical ```Open``` context action.

###```extensions```, (string array), default: ```[]```
An array of the file extensions associated with this programmatic identifier. The extensions are provided as strings without the leading period.