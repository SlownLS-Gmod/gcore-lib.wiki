Nom du VGUI : GCore:DTextEntry

# Functions : 

* ### SetLabel( sting text, array icon )
```
local pEntry = vgui.Create("GCore:DTextEntry",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetFont(GCore.Lib:GetFont(18,"Roboto"))
    :SetLabel('Votre Prénom',{type="fas",size=18,unicode="f4ff"})
```
* ### SetLabelColor(color label)
```
local pEntry = vgui.Create("GCore:DTextEntry",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetFont(GCore.Lib:GetFont(18,"Roboto"))
    :SetLabel('Votre Prénom',{type="fas",size=18,unicode="f4ff"})
    :SetLabelColor(Color(255,255,255))
```
* ### SetLabelTextColor( color text )
```
local pEntry = vgui.Create("GCore:DTextEntry",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetFont(GCore.Lib:GetFont(18,"Roboto"))
    :SetLabel('Votre Prénom',{type="fas",size=18,unicode="f4ff"})
    :SetLabelTextColor(Color(255,255,255))
```
* ### SetBackgroundColor( color text )
```
local pEntry = vgui.Create("GCore:DTextEntry",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetFont(GCore.Lib:GetFont(18,"Roboto"))
    :SetLabel('Votre Prénom',{type="fas",size=18,unicode="f4ff"})
    :SetBackgroundColor(Color(255,0,255))
```