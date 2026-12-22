Ich hatte das Problem im Terminal der falsche Computername angezeigt wurde.

Das kann man direkt im Terminal fixen 🙂 

Erstmal checken

```console 
sudo scutil --get ComputerName
sudo scutil --get LocalHostName
sudo scutil --get HostName
```

Und dann kann man direkt setzten indem man

```console 
sudo scutil --set ComputerName "newname"
sudo scutil --set LocalHostName "newname"
sudo scutil --set HostName "newname"
``` 

ausführt. 

Danach war wieder alles fein 🙂
