```
if GetNodeText('Bank',27) ~= "0" then
yield("/echo Gil gefunden")
yield("/send NUMPAD2")
yield("/wait 1.5")
yield("/send NUMPAD2")
yield("/wait 1.5")
yield("/send NUMPAD9")
yield("/wait 1.5")
yield("/send NUMPAD2")
yield("/wait 1.5")
yield("/send NUMPAD0")
else
yield("/echo kein Gil gefunden")
yield("/send ESCAPE")
end

```