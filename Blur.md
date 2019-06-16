* ### GCore.Lib:DrawBlur( panel, int amount, int density )
```
local frame = vgui.Create("GCore:DFrame")
    :SetSize(700,361)
    :Center()
    :SetDraggable(true)
    :MakePopup()
    function frame:Paint(w,h)
       GCore.Lib:DrawBlur( self, 5, 7 )
    end
```