**WORK IN PROGRESS - A LOT OF INFO FROM THIS SECTION IS STILL MISSING**
FEEL FREE TO CONTRIBUTE NEW INFORMATION TO THIS PAGE

## Table of Contents
- [Properties shared by all components](#properties-shared-by-all-components)
- [UIPanel](#uipanel)
- [UIButton](#uibutton)
- [UILabel](#uilabel)
- [UIScrollablePanel](#uiscrollablepanel)
- [UIMultiStateButton](#uimultistatebutton)
- [UICheckBox](#uicheckbox)
- [UIColorField](#uicolorfield)
- [UIDragHandle](#uidraghandle)
- [UIDropDown](#uidropdown)
- [UIGraph](#uigraph)
- [UIListBox](#uilistbox)
- [UIProgressBar](#uiprogressbar)
- [UIRadialChart](#uiradialchart)
- [UIRadialSprite](#uiradialsprite)
- [UIResizeHandle](#uiresizehandle)
- [UIScrollbar](#uiscrollbar)
- [UISlicedSprite](#uislicedsprite)
- [UITabstrip](#uitabstrip)
- [UITextField](#uitextfield)
- [UITiledSprite](#uitiledsprite)
- [UIUriSprite](#uiurisprite)

## Properties shared by all components

Name                 | Type    | Description
---------------------|---------|-------------------------------------------------------------
isEnabled            | bool    | Controls whether the component is enabled (e.g. button is clickable)
isVisible            | bool    | Controls whether the component is visible
isInteractive        | bool    |
autoSize             | bool    | Auto-sized components will auto-resize to fit their contents
clipChildren         | bool    | Whether the component will clip its children or not
anchor               | enum    | Anchor of the component e.g. <anchor>Top|Right</anchor>. Values: `TopRight`, `TopLeft`, `BottomRight`, `BottomLeft`
opacity              | float   | Opacity of the component from 0.0 to 1.0
color                | Color32 | Color tint of the component. Will be multiplied with the sprite.
disabledColor        | Color32 | Color tint of the component when isEnabled = false
area                 | Rect    |
limits               |         |
size                 | Vector2 | Size of the component in pixels e.g `<size>16.0, 12.0</size>`
relativePosition     | Vector3 | Position of the component (in pixels) relative to its parent
pivot                | enum    | Values: `TopLeft`, `TopCenter`, `TopRight`, `MiddleLeft`, `MiddleCenter`, `MiddleRight`, `BottomLeft`, `BottomCenter`,	`BottomRight`, `Arbitrary`
arbitraryPivotOffset |         | 
zOrder               | int     | Z-order of the component. Components with higher zOrder values will appear in front of components with  lower ones.
width, height        | float   | same as `<size>` but split into two different properties
minimumSize          | Vector2 | Minimum size of the component
maximumSize          | Vector2 | Maximum size of the component
tooltipAnchor        | enum    | Values: `TopRight`, `TopLeft`, `BottomRight`, `BottomLeft`
bringTooltipToFront  | bool    | 
tooltip              | string  | Tooltip message when you hover over the component

## UIPanel

Name                        | Type           | Description
----------------------------|----------------|-------------------------------------------------------------
atlas                       | UITextureAtlas | Sprite atlas that this component uses
flip                        | bool           |
backgroundSprite            | string         | Background sprite for the panel. Example: `<backgroundSprite>mySprite</backgroundSprite>`
padding                     | RectOffset     | Example: `<padding>2, 2, 0, 0</padding>`
autoLayout                  | bool           | Whether the panel should auto-layout its children
autoFitChildrenHorizontally | bool           |
autoFitChildrenVertically   | bool           |
wrapLayout                  | bool           |
autoLayoutDirection         | enum           | Values: `Horizontal`, `Vertical`
autoLayoutStart             | enum           |
useCenter                   | bool           |
autoLayoutPadding           | RectOffset     | Padding is added to every item, no matter how many items in the panel

## UIButton

Name                        | Type           | Description
----------------------------|----------------|-------------------------------------------------------------
atlas                       | UITextureAtlas | Sprite atlas that this component uses
buttonState                 | enum           | Values: `Normal`, `Hovered`, `Disabled`, `Pressed`, `Focused`
wordWrap                    | bool           |
normalBgSprite              | string         | Name of the background sprite when `buttonState`=`Normal`
hoveredBgSprite             | string         | Name of the background sprite when `buttonState`=`Hovered`
focusedBgSprite             | string         | Name of the background sprite when `buttonState`=`Focused`
pressedBgSprite             | string         | Name of the background sprite when `buttonState`=`Pressed`
disabledBgSprite            | string         | Name of the background sprite when `buttonState`=`Disabled`
normalFgSprite              | string         | Name of the foreground sprite when `buttonState`=`Normal`
hoveredFgSprite             | string         | Name of the foreground sprite when `buttonState`=`Hovered`
focusedFgSprite             | string         | Name of the foreground sprite when `buttonState`=`Focused`
pressedFgSprite             | string         | Name of the foreground sprite when `buttonState`=`Pressed`
disabledFgSprite            | string         | Name of the foreground sprite when `buttonState`=`Disabled`
disabledBottomColor         | Color32        |
tabStrip                    |                |
autoSize                    | bool           | Default: False, standard text gives height 18
horizontalAlignment         | enum           | Values: `Left`, `Center`, `Right`
verticalAlignment           | enum           | Values: `Top`, `Middle`, `Bottom`
textHorizontalAlignment     | enum           | Values: `Left`, `Center`, `Right`
textVerticalAlignment       | enum           | Values: `Top`, `Middle`, `Bottom`
textPadding                 | RectOffset     |
textColor                   | Color32        | Text color when `buttonState`=`Normal`
hoveredTextColor            | Color32        | Text color when `buttonState`=`Hovered`
pressedTextColor            | Color32        | Text color when `buttonState`=`Pressed`
focusedTextColor            | Color32        | Text color when `buttonState`=`Focused`
disabledTextColor           | Color32        | Text color when `buttonState`=`Disabled`
text                        | string         | Text of the button
textScale                   | float          | Text scale, default value: `1.0`
color                       | Color32        | Tint color when `buttonState`=`Normal`
hoveredColor                | Color32        | Tint color when `buttonState`=`Hovered`
pressedColor                | Color32        | Tint color when `buttonState`=`Pressed`
focusedColor                | Color32        | Tint color when `buttonState`=`Focused`
disabledColor               | Color32        | Tint color when `buttonState`=`Disabled`

## UILabel

Name              | Type           | Description
------------------|----------------|---------------------------------------
atlas             | UITextureAtlas | Sprite atlas that this component uses
backgroundSprite  | string         | Background sprite
prefix            | string         | Label text prefix
suffix            | string         | Label text suffix
text              | string         | Label text
textColor         | Color32        | Color of the label's text
autoSize          | bool           | Default: True, standard text gives height 18
autoHeight        | bool           | 
wordWrap          | bool           | 
textAlignment     | enum           | Values: `Left`, `Center`, `Right`
verticalAlignment | enum           | Values: `Top`, `Middle`, `Bottom`
padding           | RectOffset     | 
tabSize           |                | 

## UIScrollablePanel

Name                 | Type           | Description
---------------------|----------------|--------------------------------------
useScrollMomentum    | bool           | 
useTouchMouseScroll  | bool           | 
scrollWithArrowKeys  | bool           | 
freeScroll           | bool           | 
atlas                | UITextureAtlas | 
backgroundSprite     | string         | 
autoReset            | bool           | 
scrollPadding        | RectOffset     | 
autoLayout           | bool           | 
wrapLayout           | bool           | 
autoLayoutDirection  | enum           | Values: `Horizontal`, `Vertical`
autoLayoutStart      | enum           | Values: `TopLeft`, `BottomLeft`, `TopRight`, `BottomRight`
useCenter            | bool           | 
autoLayoutPadding    | RectOffset     |
scrollPosition       | float          |
scrollWheelAmount    | float          |  
scrollWheelDirection | enum           | Values: `Horizontal`, `Vertical`

## UIMultiStateButton
- See [Skin module reference - 1.7 Working with UIMultiStateButtons](https://github.com/AlexanderDzhoganov/Skylines-Sapphire/wiki/Skin-module-reference#16-working-with-uimultistatebuttons)

## UICheckBox

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIColorField

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIDragHandle

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIDropDown

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIGraph

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIListBox

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIProgressBar

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIRadialChart

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIRadialSprite

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIResizeHandle

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIScrollbar

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UISlicedSprite

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UITabstrip

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UITextField

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UITiledSprite

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

## UIUriSprite

Name                 | Type           | Description
---------------------|----------------|--------------------------------------

and many more. You can look up properties using ModTools or by opening `C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\Cities_Data\Managed\ColossalManaged.dll` with [ILSpy](http://ilspy.net/) and looking at the list of `ColossalManaged.UI` classes and their properties.