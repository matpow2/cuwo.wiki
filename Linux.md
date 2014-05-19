**The following instructions explain how you run _cuwo_ from source on Linux.**

## Method 1 (bootstrap.sh)

This method is necessary if your distro does not have packages for Python 3.4 or 3.3.
It also makes installation a lot more convenient, since it wraps the whole install in one .sh file.

1. First, install the prerequisites for Python 3.4, curl, and git.
 * Ubuntu/Debian:
 `sudo apt-get install -y curl git build-essential libsqlite3-dev libssl-dev libbz2-dev`
2. Create a new directory (e.g. `~/cuwo`) and `cd` into it.
3. Run `curl -L https://raw.githubusercontent.com/matpow2/cuwo/master/bootstrap.sh | bash`

## Method 2 (manual)

1. Checkout the repository from GitHub or get the souce [here](https://github.com/matpow2/cuwo/archive/master.zip).
2. Unzip the package (to e.g. `~/cuwo`) and `cd` into it.
3. Install either python3.3 or python3.4, and python-dev
 * Python 3.4:
   * Debian/Ubuntu:
     `sudo apt-get install -y python3.4 python-dev python-pip build-essential`
 * Python 3.3:
   * Debian/Ubuntu:
     `sudo apt-get install -y python3.3 python-dev python-pip build-essential`
4. Install Cython (and asyncio on Python 3.3)
 * Python 3.4: `sudo pip install cython`
 * Python 3.3: `sudo pip install cython asyncio`
5. Put the Server.exe file with MD5 `A6FC5AA34068B5B80C53B2439C65BE3B` into the `data` folder.
 * `curl -o ./data/Server.exe http://cuwo.org/Server.exe`
6. Build cuwo
 * `sh build.sh`

## Running

1. Place the `data1.db` and `data4.db` files from Cube World in the `data` folder.
2. Edit `config/base.py` to your liking. You should perhaps edit 'server_name' and the 'PASSWORDREPLACEME' key, which is the default password for administration purposes.
3. Start your *cuwo* server with `sh run_server.sh` and have fun.

If you have any (reproducible) issues [post them here on GitHub](https://github.com/matpow2/cuwo/issues/new) or [come to #cuwo on EsperNet IRC](http://webchat.esper.net/?channels=cuwo&prompt=1).