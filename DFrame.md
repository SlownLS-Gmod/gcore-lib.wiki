Nom du VGUI : GCore:DFrame

# Functions : 

* ### SetHeader( sting text, int height, array {marginRight = x}, int marginLeft )
```
local frame = vgui.Create("GCore:DFrame")
    :SetSize(w,h)
    :SetHeader("G-Core Lib",50,{marginRight = 10})
    :Center()
    :SetDraggable(true)
    :MakePopup()
```
* ### SetHeaderColor(color Background, color Text)
```
local frame = vgui.Create("GCore:DFrame")
    :SetSize(w,h)
    :SetHeaderColor(Color(255,255,255,255), Color(0,0,0,255))
    :Center()
    :SetDraggable(true)
    :MakePopup()
```
* ### SetBackgroundColor( color Background )
```
local frame = vgui.Create("GCore:DFrame")
    :SetSize(w,h)
    :SetBackgroundColor(Color(255,255,255,255))
    :Center()
    :SetDraggable(true)
    :MakePopup()
```
* ### FadeIn( int Time )
* ### FadeOut( int Time, bool Close, callback )
* ### UnPopup() - Remove MakePopup()
* ### SetBorderRadius(number raduis)