For [this reason](https://github.com/maaaaz/webscreenshot/wiki/FAQ#ssltls-errors-in-old-phantomjs), ensure to install a version > 2

### Linux (Debian, Ubuntu, Kali and [distributions providing a native package](https://pkgs.org/search/?q=phantomjs))
1. `apt-get update && apt-get install phantomjs` (replace `apt-get` by your distribution package manager)

### Linux (other distributions)
0. First, install [some dependencies](https://www.vultr.com/docs/how-to-install-phantomjs-on-ubuntu-16-04)

1. Get the latest phantomjs program. The current version was 2.1.1 at the time of writing this tutorial.  
    ``http://phantomjs.org/download.html``  
    ``https://bitbucket.org/ariya/phantomjs/downloads``  

2. Download it on your system (choose 32 or 64bits) and untar it wherever you want, let's say `/opt`  
    ``$ cd /opt``  
    ``$ wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2``  
    ``$ tar xvf phantomjs-2.1.1-linux-x86_64.tar.bz2``  
  
3. Make a symlink to the phantomjs binary in your `/usr/local/bin` directory  
    ``$ ln -s /opt/phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/local/bin/phantomjs``  

4. Execute the binary with the `-v` option to check that everything works  
    ``$ phantomjs -v``  
    ``2.1.1``  

### Windows
1. Get the latest phantomjs program. The current version was 2.1.1 at the time of writing this tutorial.  
    ``http://phantomjs.org/download.html``  
    ``https://bitbucket.org/ariya/phantomjs/downloads``  
  
2. Download it on your system  and untar it wherever you want, let's say `C:\Program Files\phantomjs-2.1.1-windows`  
  
3. Add `C:\Program Files\phantomjs-2.1.1-windows` to the PATH environment variable (user or system, whatever)  
  
4. Open a command prompt and execute the binary with the `-v` option to check that everything works  
    ``phantomjs -v``  
    ``2.1.1``

### macOS
`webscreenshot` is not tested on macOS but [this post](https://github.com/maaaaz/webscreenshot/issues/21#issuecomment-719466021) explains that `phantomjs` can be installed that way:
1. ``$ brew tap homebrew/cask``
2. ``$ brew cask install phantomjs``