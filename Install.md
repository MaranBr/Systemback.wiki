**Install Systemback**

In the Systemback root directory, run dpkg command to install the packages:

```
$ cd Systemback
```
```
$ sudo dpkg -i *.deb
```

**Dependency Issues**

If there are dependency issues, install the missing dependencies with the following command:

```
$ sudo apt-get install -f
```

Then install the Systemback packages again:

```
$ sudo dpkg -i *.deb
```