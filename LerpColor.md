* ### GCore.Lib:LerpColor(panel btn,string nameUnique, array [default=Color(), to=Color()], bool IsHovered, int timeAnimationFade)
```
local col = GCore.Lib:LerpColor(
        self,
        "btnColor",
        { 
            default = Color(x,x,x),
            to = Color(x,x,x)
        },
        self:IsHovered(),
        7
    )

surface.SetDrawColor(col)
surface.DrawRect(0,0,w,h)
```
* ### SetHeaderColor(color Background, color Text)
```