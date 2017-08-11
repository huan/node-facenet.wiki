Welcome to the node-facenet wiki!

# FAQ

### Package cairo was not found in the pkg-config search path.

Error message:

```shell
Package cairo was not found in the pkg-config search path.
Perhaps you should add the directory containing `cairo.pc'
to the PKG_CONFIG_PATH environment variable
No package 'cairo' found
```

For Linux:

```shell
sudo apt-get install libcairo2-dev libjpeg8-dev libpango1.0-dev libgif-dev build-essential g++
```

For Mac:

```shell
brew install cairo
```