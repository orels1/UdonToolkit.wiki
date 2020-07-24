> A collection of attributes to create custom UIs for your own behaviours

## Class Attributes

The following attributes are only available to use with classes. Make sure to always inherit from `UTController` base class or they will not do anything.

### CustomName  

`[CustomName(string name)]`

Sets a custom name shown in the controller's header bar.  
Shows `<NameOfControllerClass>` with `Controller` part stripped by default, e.g. `MyBehaviourController` would be shown as `MyBehaviour` by default

```cs
[CustomName("My Fancy Controller")]
public class MyBehaviourController : UTController {}
```

![](https://cdn.vrchat.sh/ut/Custom%20Name.png)

***

### HelpMessage  

`[HelpMessage(string message)]`

Displays a box with some text below the controller's header bar and above the rest of the UI.  
Usually used to describe the purpose of the behaviour if it is not obvious, or to warn user about anything in particular.

```cs
[HelpMessage("This behaviour should be enabled at all times")]
public class MyBehaviourController : UTController {}
```

![](https://cdn.vrchat.sh/ut/Help%20Message.png)

***

### ControlledBehaviour  

`[ControlledBehaviour(Type udonSharpBehaviour)]`

Automatically adds an UdonBehaviour of the specified type to the game object if no Udon Behaviour component is provided. Makes the setup easier for the end user, allowing them to just add the Controller which will take care of everything else.

```cs
[ControlledBehaviour(typeof(MyBehaviour))]
public class MyBehaviourController : UTController {}
```

**Note:** this works by searching through UdonSharpProgramAssets to find the corresponding class. Make sure to create the program asset and the class  before adding this attribute.

## Field Attributes

These attributes are meant to go on public fields of your Controller. They serve as UI buiding blocks and provide an ability to react to value changes, for example if you would like to do something specific in the scene when user checks a checkbox.

**Note**: these attributes use a property modifier approach, as unity doesn't allow to stack multiple property drawers otherwise. Make sure to use them in combination with a `[UTEditor]` or an `[UdonPublic]` attribute or they will not do anything. Both of those should go last in the chain, right before the `public` keyword.

### Common Parameters

Some attributes share parameter names. One of such parameters is `methodName`. In most cases you will be able to pass either a method or a variable name to it (where it makes sense, there are exceptions and they are mentioned separately).

```cs
// Will execute `ShouldShowBox` to determine whether the box should be visible
[HelpBox("", "ShouldShowBox")] [UdonPublic];
public bool active;

// Must return `bool`
public bool ShouldShowBox() {
  return active;
}
```

To use a variable instead of a method - prefix the variable name with `@`, you can also invert the variable value by adding `!` after that.

```cs
// Will show if active is `true`
[HelpBox("", "@active")] [UdonPublic];
public bool active;

// Will show if active is `false`
[HelpBox("", "@!active")] [UdonPublic];
public bool active;
```

This can be any public variable of a class, doesn't have to be specifically the same variable. You can use something like `[HideInInspector]` for storing the state of the box without displaying it in the editor.

### SectionHeader  

`[SectionHeader(string title)]`

Displays a visual separator box with some text

```cs
[SectionHeader("General")][UdonPublic]
public Transform sourceTransform;
```

![](https://cdn.vrchat.sh/ut/Section%20Header.png)

***

### HelpBox  

`[HelpBox(string message, [string methodName])]`

Displays a box with a help message. You can conditionally hide and show the box based on a method or variable. See [Common Parameters](https://github.com/orels1/UdonToolkit/wiki/Attributes#common-parameters) for more info.

```cs
// Always visible
[HelpBox("This option disables rotation transfer")]
[UdonPublic]
public bool ignoreRotation;

// Only visible if provided variable is set to `true`
[HelpBox("This option disables rotation transfer", "@ignoreRotation")]
[UdonPublic]
public bool ignoreRotation;

// Only visible if provided variable is set to `false`
[HelpBox("This option disables rotation transfer", "@!ignoreRotation")]
[UdonPublic]
public bool ignoreRotation;

// Only visible if the provided method returns `true`
[HelpBox("This option disables rotation transfer", "ShowIgnoreHelp")]
[UdonPublic]
public bool ignoreRotation;

public bool ShowIgnoreHelp() {
  return ignoreRotation;
}
```

![](https://cdn.vrchat.sh/ut/Help%20Box.png)

***

### HideIf  

[HideIf(string methodName)]

Hides the field based on the provided method or variable. See [Common Parameters](https://github.com/orels1/UdonToolkit/wiki/Attributes#common-parameters) for more info.

```cs
public bool enableEffects = true;

// Hides the field if `enableEffects` is unchecked
[HideIf("@!enableEffects")]
[UdonPublic]
public float effectsDuration;

public bool skipTransition;

// Hides the field if `skipTransition` is checked
[HideIf("This option disables rotation transfer", "@skipTransition")]
[UdonPublic]
public float transitionDuration;

// Hides the fields if the provided method returns true
public bool enableEffects;
public float effectsDuration;

[HideIf("HideExtras")]
[UdonPublic]
public bool extraOption1;

[HideIf("HideExtras")]
[UdonPublic]
public bool extraOption2;

public bool HideExtras() {
  return enableEffects && effectsDuration > 0;
}
```

***

### HideLabel  
### OnValueChanged  
### ListView  
### Horizontal  
### RangeSlider  
### Popup  
### Toggle   
### UdonPublic  
### UTEditor  

## Method Attributes

### Button