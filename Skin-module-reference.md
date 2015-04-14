### Table of contents
- 1.0 [Overview of a module](#10-overview-of-a-module)
- 1.1 [List of supported component types](#11-list-of-supported-net-types)
- 1.2 [Matching components with regular expressions](#12-matching-components-with-regular-expressions)
- 1.3 [Optional matching](#13-optional-matching)
- 1.4 [Sticky properties](#14-sticky-properties)
- 1.5 [Raw colors](#15-raw-colors)
- 1.6 [Working with UIMultiStateButtons](#16-working-with-uimultistatebuttons)
- 1.7 [Aspect attribute](#17-aspect-attribute)

### 1.0 Overview of a module

A skin module is any XML text file with correct Sapphire structure. The structure is described below.

Every skin module is enclosed in `<UIView>`/ `</UIView>` tags.
e.g.
```
<UIView>
  .. module contents ..
</UIView>
```

At the root of every module are one or more `<Component>` selectors. A `<Component>` selector can reference any UI component
such as panels, labels, sliders, scrollviews etc. Components are uniquely identified by their name and their place in the hierarchy.
For example, to define a `<Component>` selector with name `MyTestPanel` we'll do something like:
```
<UIView>
  <Component name="MyTestPanel">
    
  </Component>
</UIView>
```

Inside each `<Component>` selector you can specify one or more component properties to be changed. A descriptive list of the properties
of each component can be found by decompiling `ColossalManaged.dll` or by using ModTools. 

Component properties are defined like this:
```
<property>value</property>
```
e.g.
```
<UIView>
  <Component name="MyTestPanel">
    <size>12.0, 16.0</size>
  </Component>
</UIView>
```
will set `MyTestPanel`'s size to x = 12.0 and y = 16.0.

Components in the UI have sub-components. You access them by defining nested `<Component>` tags like this:
```
<UIView>
  <Component name="MyTestPanel">
    <Component name="MyTestChild">
    
    </Component>
  </Component>
</UIView>
```

Where `MyTestChild` is a child component of `MyTestPanel`.

### 1.1 List of supported .NET types

So far the following types can be set through Sapphire:
- All built-in types - `int`, `uint`, `float`, `string`, `bool`, etc
- `Vector2`, `Vector3` and `Vector4`
- `Rect` and `RectOffset`
- `Color` and `Color32`
- Enums

### 1.2 Matching components with regular expressions

It's possible to select several components at once using regular expressions. Here is an example

```xml
<Component name=".*" name_regex="true">
  <textScale optional="true">1.2</textScale>
</Component>
```

This will select all components whose names match `.*` (i.e. all components) and set their `textScale` property (if it exists, note the `optional` attribute).
 
It is also possible to recursively match components at all hierarchy levels with the `recursive` attribute.
Example:
```xml
<Component name=".*" name_regex="true" recursive="true">
  <textScale optional="true">1.2</textScale>
</Component>
```

Will match all child components recursively and set their `textScale` to 1.2.

For learning regular expressions use one of the many guides on the internet or [specifically this one](http://regexone.com/).

### 1.3 Optional matching

It's possible to optionally match components and properties (meaning, don't produce an error if the component/ property doesn't exist, rather continue applying the skin). This is done using the `optional` attribute. Use `optional` if you are not certain that the component you are selecting will actually exist in the scene (e.g. a component created by a mod that may or may not be installed/ enabled).

For example:

```xml
<Component name="FooBar" optional="true">
  <color>Black</color>
</Component>
```

Will match component `FooBar` if it exists, and silently continue if it doesn't. The same thing is possible for properties:

```xml
<UIView>
  <Component name=".*" name_regex="true" recursive="true">
    <backgroundSprite optional="true">mySprite</backgroundSprite>
  </Component>
</UIView>
```
Will set the `backgroundSprite` of all components to `mySprite`, but only for components which actually have the `backgroundSprite` property to begin with.

### 1.4 Sticky properties

Sometimes you want some component property to "stick". Meaning that you want to keep the property at a certain value even if any code changes it after your skin is applied. This is very useful for `<zOrder>` where some menu operations may leave your UI components in a badly ordered state. In these cases you can use the `sticky` attribute to have the property get re-set every frame by the framework.
Example:

```xml
<Component name="MyComponent">
  <zOrder sticky="true">9999</zOrder>
</Component>
```

Forces `MyComponent` to be on top of all other components.

Note that while you can make each and every property `sticky` - it would be a **very bad idea** to do so. Sticky properties have a non-trivial performance- cost per frame, so use them sparingly!

### 1.5 Raw colors

It is possible to assign a color property directly without having to define a named colors.
Use the "raw" attribute to tell the parser the you are passing raw color values. Only the RGBA format is supported

Example
```xml
<Component name="FooBar">
  <textColor raw="true">255, 0, 255, 255</textColor>
</Component>
```
will set `FooBar`'s `textColor` to magenta.

### 1.6 Working with UIMultiStateButtons

There are several UI components which use the `UIMultiStateButton` class. This type of control represents a button with several different states - and therefore different normal, hovered, pressed, etc. sprites for each state. It is not possible to set these button's sprites the usual way (e.g. by setting `<normalBgSprite>` or `<hoveredFgSprite>`). Here is an example of how to work with multi-state buttons:

```xml
<Component name="Play"> <!-- note: "Play" is assumed to be a UIMultiStateButton -->
	<atlas>PlayButtonAtlas</atlas>
	
<!-- Use the <SpriteState> tag to define the sprites used for a specific state.
Index is the zero- based index of the state. Type is one of "foreground" or "background" -->
	<SpriteState index="0" type="foreground">
		<normal>ButtonPlay</normal>
		<hovered>ButtonPlayHovered</hovered>
		<focused>ButtonPlayFocused</focused>
		<pressed>ButtonPlayPressed</pressed>
	</SpriteState>
	
	<SpriteState index="0" type="background">
		<normal>ButtonTimeLeft</normal>
		<hovered>ButtonTimeLeftHovered</hovered>
		<focused>ButtonTimeLeft</focused>
		<pressed>ButtonTimeLeftPressed</pressed>
	</SpriteState>
	
	<SpriteState index="1" type="foreground">
		<normal>ButtonPause</normal>
		<hovered>ButtonPauseHovered</hovered>
		<focused>ButtonPauseFocused</focused>
		<pressed>ButtonPausePressed</pressed>
	</SpriteState>
	
	<SpriteState index="1" type="background">
		<normal>ButtonTimeLeft</normal>
		<hovered>ButtonTimeLeftHovered</hovered>
		<focused>ButtonTimeLeft</focused>
		<pressed>ButtonTimeLeftPressed</pressed>
	</SpriteState>
</Component>
```

### 1.7 Aspect attribute

You can tell Sapphire that a specific property should be set only if the user is running a specific aspect-ratio. For example to set two different relativePosition's to component `Foobar` you could use:

```xml
<Component name="FooBar">
  <relativePosition aspect="16:9">120.0, 12.0</relativePosition>
  <relativePosition aspect="16:10">130.0, 14.0</relativePosition>
</Component>
```

The strings you can pass to the `aspect` attribute can be any of `any`, `16:9`, `16:10`, `4:3`, `21:9`. All properties without an `aspect` attribute use `any` by default.