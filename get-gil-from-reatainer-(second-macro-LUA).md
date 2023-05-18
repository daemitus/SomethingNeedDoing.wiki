```
if GetNodeText('Bank',27) ~= "0" then
yield("/echo Gil gefunden")
yield("/wait 2")
while ( GetNodeText('Bank',25) ~= "0" )
do
yield("/wait 1.5")
yield("/send NUMPAD2")
yield("/wait 1.5")
yield("/send NUMPAD9")
end
yield("/wait 1.5")
yield("/send NUMPAD2")
yield("/wait 1.5")
yield("/send NUMPAD0")
else
yield("/echo kein Gil gefunden")
yield("/send ESCAPE")
end

```