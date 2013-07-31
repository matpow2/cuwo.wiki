**The following instructions explain how you run _cuwo_ on Linux.**

1. Download the Zip-file from [here](https://github.com/matpow2/cuwo/archive/master.zip).
2. Unzip the package and move it to your favorite place.
3. Mark the *run_server.sh* as executable with `chmod +x run_server.sh`.
4. Install python2.7 and python-twisted

   Debian/Ubuntu: apt-get install python2.7 python-twisted  
   Archlinux: pacman -S twisted  
   Other: Search and install twisted in your package manager, otherwise compile it yourself.

5. Edit config/base.py to your liking. You should perhaps edit 'server_name' and the 'PASSWORDREPLACEME' key, which is the default password for administration purposes.
6. Start your *cuwo* server with `./run_server.sh` and have fun.

If you have any (reproducible) issues [post them here on GitHub](https://github.com/matpow2/cuwo/issues/new) or [come to #cuwo on EsperNet IRC](http://webchat.esper.net/?channels=cuwo&prompt=1).