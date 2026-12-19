Einen User zu löschen geht super easy :-)

**Nur Konto entfernen (Home-Verzeichnis behalten)**
```console
sudo deluser benutzername
```

**Konto samt Home-Verzeichnis löschen**
```console
sudo deluser --remove-home benutzername
```

**Alle Dateien des Users im System löschen**
```console
sudo deluser --remove-all-files benutzername
```

Beispiel:

![user create ink sudo group](https://github.com/friedlandreas/Guides/blob/b43a39bc403155d06bf500ba6cc808e8191e3195/images/user-delete-inkl-homefolder.png)
