Welcome to the docker-img wiki!

Install the scala plugin for eclipse:

```bash
Xvfb :1 -screen 0 1024x768x24 & DISPLAY=:1 ./eclipse/eclipse -nosplash -consolelog -debug -application org.eclipse.equinox.p2.director -repository http://download.eclipse.org/releases/juno/ -installIU org.scala-ide.sdt.feature.feature.group
```

> require eclipse juno