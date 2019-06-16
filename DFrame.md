Nom du VGUI : GCore:DFrame

# Functions : 

* ### SetHeader( sting text, int height, array {marginRight = x}, int marginLeft )
```
local frame = vgui.Create("GCore:DFrame")
    :SetSize(700,361)
    :SetHeader("G-Core Lib",50,{marginRight = 10})
    :Center()
    :SetDraggable(true)
    :MakePopup()
```
* ### SetHeaderColor(color Background, color Text)
```
local frame = vgui.Create("GCore:DFrame")
    :SetSize(700,361)
    :SetHeaderColor(Color(255,255,255,255), Color(0,0,0,255))
    :Center()
    :SetDraggable(true)
    :MakePopup()
```
* ### SetBackgroundColor( color Background )
```
local frame = vgui.Create("GCore:DFrame")
    :SetSize(700,361)
    :SetBackgroundColor(Color(255,255,255,255))
    :Center()
    :SetDraggable(true)
    :MakePopup()
```