**The following instructions explain how you run _cuwo_ on Linux.**

1. Checkout the repository from GitHub or get the souce [here](https://github.com/matpow2/cuwo/archive/master.zip).
2. Unzip the package and move it to your favorite place.
3. Mark the *run_server.sh* as executable with `chmod +x run_server.sh`.
4. Install python2.7, python-twisted, python-dev and cython
 * Debian/Ubuntu: `sudo apt-get install python2.7 python-twisted python-dev cython build-essential`
 * Arch Linux: `pacman -S twisted cython2`
 * Other: Search and install twisted/cython in your package manager, otherwise compile it yourself.
 * **NOTE:** You need Cython version 0.19 or higher. If your distro doesn't come with a recent
   version, use `sudo apt-get install python-pip && sudo pip install cython` or equivalent to install it.
5. Place the `data1.db`, `data2.db` and `Server.exe` files in the `data` folder.
 * Specifically, you will need the Server.exe file with the MD5 hash `A6FC5AA34068B5B80C53B2439C65BE3B`.  
Since this is an older version, you can't get it with the current launcher. You can get it [here](http://cuwo.org/Server.exe). See [issue #150](https://github.com/matpow2/cuwo/issues/150)
6. Run `sh build.sh` to build the C++ extension modules.
7. Edit `config/base.py` to your liking. You should perhaps edit 'server_name' and the 'PASSWORDREPLACEME' key, which is the default password for administration purposes.
8. Start your *cuwo* server with `./run_server.sh` and have fun.

If you have any (reproducible) issues [post them here on GitHub](https://github.com/matpow2/cuwo/issues/new) or [come to #cuwo on EsperNet IRC](http://webchat.esper.net/?channels=cuwo&prompt=1).