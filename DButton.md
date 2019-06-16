Nom du VGUI : GCore:DButton

# Functions : 

* ### SetDefaultText( sting text, array icon )
```
local btn = vgui.Create("GCore:DButton",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetFont(GCore.Lib:GetFont(18,"Roboto"))
    :SetDefaultText('Valider',{type="fas",size=18,unicode="f00c"})
```
* ### SetBackgroundColor(color default, color to)
```
local btn = vgui.Create("GCore:DButton",frame)
    :SetSize(w,h)
    :SetPos(w,y)
    :SetFont(GCore.Lib:GetFont(18,"Roboto"))
    :SetDefaultText('Valider',{type="fas",size=18,unicode="f00c"})
    :SetBackgroundColor(Color(255,255,255),Color(0,0,0))
```