Nom du VGUI : GCore:DScrollPanel

# Functions : 

* ### AddIconLayout( int SpacerX, int SpacerY )
```
local pList = vgui.Create("GCore:DScrollPanel",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :AddIconLayout(10,10)
```

* ### SetSearchBar( panel, string value )
```
local pSearch = vgui.Create("GCore:DTextEntry",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :SetFont(GCore.Lib:GetFont(16,"Roboto"))
    :SetLabel('Nom du joueur',{type="fas",size=18,unicode="f002"})

local pList = vgui.Create("GCore:DScrollPanel",frame)
    :SetSize(w,h)
    :SetPos(x,y)
    :AddIconLayout(10,10)
    :SetSearchBar(pSearch,"name")

for k,v in SortedPairs(player.getAll()) do
    local pMdl = vgui.Create("DPanel",pList:GetIconLayout())
        pMdl.name = v:Nick()             
end    
```
* ### PaintScrollBar( color base, color up, color down, color grip )
* ### SetHideButtons( bool true/false )