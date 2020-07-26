UdonToolkit is not just a set of prebuilt behaviours, but also a UI system built using Unity's Custom Property Drawers and Attributes that allows you to quickly create user friendly UI. It also manages all of the data syncing behind the scenes.

## Creating a custom controller

> If you already have an existing behaviour - check out the [Controller Generator](https://github.com/orels1/UdonToolkit/wiki/Create-Your-Own#controller-generator) to scaffold the basic setup automatically.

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

> **Tip**: You can use `UTTestController` as a reference for your own

## UTController class

`UTController` provides some extra things apart from just syncing variables marked as `[UdonPublic]`. It stores a reference to the currently attached UdonBehaviour in the variable called `uB` so you can use it in your code, e.g. to make a button that sends a custom event in playmode.

```cs
[Button("Activate")]
public void Activate() {
  if (uB == nul) return;
  uB.SendCustomEvent("Activate");
}
```

Another thing that might be useful when creating your own UIs is the `SetupController` override. This method is called every time before the main UI render so you can use it to check the current variables and maybe perform some actions based on that.

```cs
[HideInInspector] public bool isLinear;

// Udon Toolkit uses this in FogAdjustmentController to read the current fog mode and set an internal bool to display controls for the relevant fog type
public override void SetupController() {
  isLinear = RenderSettings.fogMode == FogMode.Linear;
}

// Now we can use this value in [HideIf]
[HideIf("@isLinear")][UdonPublic] public float activeFogDensity;
```

## Controller Generator

A built-in Udon Toolkit tool to automatically scaffold a controller from a source Udon Program Asset (Udon Graph / Assembly / UdonSharp).

![](https://cdn.vrchat.sh/ut/cg/controller_generator_base.png)

Follow these steps to generate a basic controller

- In the Unity top bar click `Window` -> `UdonToolkit` -> `Controller Generator`
- That will open a generator window which will always stay on top until you close it
- Drag your program source into the `Source` field
- That will populate the basic info for you based on the source name
- Change the `Controller Name` and `Controller Filename` if you want
- Click `Generate`
- This will create a new `cs` file in `Assets/UTControllers` folder

![](https://cdn.vrchat.sh/ut/cg/controller_generator_success.png)

- After unity finishes the compilation process - navigate to the folder and drag the created file onto your Game Object
- The generated UI should now appear

![](https://cdn.vrchat.sh/ut/cg/controller_generator_example.png)