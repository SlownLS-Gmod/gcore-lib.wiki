Nom du VGUI : GCore:DCheckBox

# Functions : 

* ### SetLabel( sting text, array [font="", color = Color()] )
```
local pCheckBox = vgui.Create("GCore:DCheckBox",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetLabel("Mon super label", {
        font = GCore.Lib:GetFont(18,"Roboto"),
        color = color_white
    })
```
* ### SetCheckBoxColor(color default, color to)
```
local pCheckBox = vgui.Create("GCore:DCheckBox",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetLabel("Mon super label", {
        font = GCore.Lib:GetFont(18,"Roboto"),
        color = color_white
    })
    :SetCheckBoxColor( Color(255,255,255), Color(0,0,0) )
```
* ### AddToRadio( panel DRadio )
```
local pCheckBox = vgui.Create("GCore:DCheckBox",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetLabel("Mon super label", {
        font = GCore.Lib:GetFont(18,"Roboto"),
        color = color_white
    })
    :AddToRadio( panel DRadio )
    :SetValueRadio( "maValeur" )


   // getValue to radio = dradio::GetValueRadio()
```