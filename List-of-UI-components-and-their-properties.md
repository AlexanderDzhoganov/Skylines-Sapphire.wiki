#### WORK IN PROGRESS - A LOT OF INFO FROM THIS SECTION IS STILL MISSING
#### FEEL FREE TO CONTRIBUTE NEW INFORMATION TO THIS PAGE

#### Properties shared by all components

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

#### UIPanel

Name                        | Type        | Description
----------------------------|-------------|-------------------------------------------------------------
atlas                       | SpriteAtlas | Sprite atlas that this component uses
flip                        | bool        |
backgroundSprite            | string      | Background sprite for the panel. Example: `<backgroundSprite>mySprite</backgroundSprite>`
padding                     | RectOffset  | Example: `<padding>2, 2, 0, 0</padding>`
autoLayout                  | bool        | Whether the panel should auto-layout its children
autoFitChildrenHorizontally | bool        |
autoFitChildrenVertically   | bool        |
wrapLayout                  | bool        |
autoLayoutDirection         | enum        | Values: `Horizontal`, `Vertical`
autoLayoutStart             | enum        |
useCenter                   | bool        |
autoLayoutPadding           | RectOffset  |

### UIButton
- `atlas` - SpriteAtlas - Sprite atlas that this component uses
- `buttonState` - `Normal`, `Hovered`, `Disabled`, `Pressed`, `Focused`
- `wordWrap` - bool
- `normalBgSprite`, `hoveredBgSprite`, `focusedBgSprite`, `pressedBgSprite`, `disabledBgSprite` - string
- `normalFgSprite`, `hoveredFgSprite`, `focusedFgSprite`, `pressedFgSprite`, `disabledFgSprite` - string
- `disabledBottomColor` - Color32
- `tabStrip`
- `autoSize` - bool
- `horizontalAlignment` - `Left`, `Center` or `Right`
- `verticalAlignment` - `Top`, `Middle` or `Bottom`
- `textHorizontalAlignment` - `Left`, `Center` or `Right`
- `textVerticalAlignment` - `Top`, `Middle` or `Bottom`
- `textPadding` - RectOffset
- `textColor`, `hoveredTextColor`, `pressedTextColor`, `focusedTextColor` - Color32 - Color of the button's text
- `text` - Text of the button
- `textScale` - Text scale
- `color`, `hoveredColor`, `pressedColor`, `focusedColor` - Color32

### UILabel
- `atlas` - SpriteAtlas - Sprite atlas that this component uses
- `backgroundSprite` - string
- `prefix` - string
- `suffix` - string
- `text` - string
- `textColor` - Color32
- `autoSize` - bool
- `autoHeight` - bool
- `wordWrap` - bool
- `textAlignment` - `Left`, `Center`, `Right`
- `verticalAlignment` - `Top`, `Middle`, `Bottom`
- `padding` - RectOffset
- `tabSize`

### UIScrollablePanel
- `useScrollMomentum` - bool
- `useTouchMouseScroll` - bool
- `scrollWithArrowKeys` - bool
- `freeScroll` - bool
- `atlas` - SpriteAtlas
- `backgroundSprite` - string
- `autoReset` - bool
- `scrollPadding` - RectOffset
- `autoLayout` - bool
- `wrapLayout` - bool
- `autoLayoutDirection` - `Horizontal`, `Vertical`
- `autoLayoutStart` - `TopLeft`, `BottomLeft`, `TopRight`, `BottomRight`
- `useCenter` - bool
- `autoLayoutPadding` - RectOffset
- `scrollPosition` - float
- `scrollWheelAmount` - float
- `scrollWheelDirection` - `Horizontal`, `Vertical`

### UIMultiStateButton
- See `1.7 Working with UIMultiStateButtons`

and many more. You can look up properties using ModTools or by opening `C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\Cities_Data\Managed\ColossalManaged.dll` with [ILSpy](http://ilspy.net/) and looking at the list of `ColossalManaged.UI` classes and their properties.