UdonToolkit is not just a set of prebuilt behaviours, but also a UI system built using Unity's Custom Property Drawers and Attributes that allows you to quickly create user friendly UI. It also manages all of the data syncing behind the scenes.

## Creating a custom controller

Creating a custom controller for your Udon Behaviour goes as follows

- Prepare a new GameObject with an UdonBehaviour you want to control
- Create a new folder called Controllers somewhere in your project
- Create a new C# class called `<YourBehaviourName>Controller` which inherits from `UTController`

```cs
public class FogAdjustmentController : UTController {}
```

- Define public variables in that class adding `[UdonPublic]` attribute to them 

```cs
[UdonPublic]
public float activeFogStart;
```

- If you call the variables the same as in your Udon Behaviours - that's it. UTController class will take care of saving them on change for you. If you want to specify a different name for better readability in UI, while keeping the names inside of UdonBehaviours the same, you can pass a custom name

```cs
[UdonPublic("myCrypticName")]
public float userFriendlyNameHere;
```

- And you're done! Now its time to add all the different variables and utilize [attributes](https://github.com/orels1/UdonToolkit/wiki/Attributes) provided by UdonToolkit to make your UI shine.
- You can also use any of Unity's built-in attributes with `[UdonPublic]`, altho not everything is compatible with some of the more complex ones in the Toolkit, so just experiment and see what works! And if something breaks in the process - [feel free to submit an issue](https://github.com/orels1/UdonToolkit/issues/new) ;)
