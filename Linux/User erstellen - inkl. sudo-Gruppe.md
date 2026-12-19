Um einen User zu erstellen und ihn direkt der Sudo-Gruppe hinzuzufügen macht man am besten:

```console
sudo useradd -m -s /bin/bash -G sudo USERNAME
sudo passwd USERNAME
```
also z.B. um dem User peter zu erstellen

```console
sudo useradd -m -s /bin/bash -G sudo peter
sudo passwd peter
```
fertig :-)

![user create ink sudo group](https://github.com/friedlandreas/Guides/blob/b43a39bc403155d06bf500ba6cc808e8191e3195/images/user-create-inkl-sudo-group.png)

