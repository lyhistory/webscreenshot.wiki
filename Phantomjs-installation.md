### Linux (Debian, Ubuntu)
1. `apt-get update && apt-get install phantomjs`

### Linux (other distributions, for example Kali)
1. Get the latest phantomjs program. The current version was 1.9.7 at the time of writing this tutorial.  
    ``http://phantomjs.org/download.html``  
    ``https://bitbucket.org/ariya/phantomjs/downloads``  

2. Download it on your system (choose 32 or 64bits) and untar it wherever you want, let's say `/opt`  
    ``$ cd /opt``  
    ``$ wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-x86_64.tar.bz2``  
    ``$ tar xvf https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-x86_64.tar.bz2``  
  
3. Make a symlink to the phantomjs binary in your `/usr/local/bin` directory  
    ``$ ln -s /opt/phantomjs-1.9.7-linux-i686/bin/phantomjs /usr/local/bin/phantomjs``  

4. Execute the binary with the `-v` option to check that everything works  
    ``$ phantomjs -v``  
    ``1.9.7``  

### Windows
1. Get the latest phantomjs program. The current version was 1.9.7 at the time of writing this tutorial.  
    ``http://phantomjs.org/download.html``  
    ``https://bitbucket.org/ariya/phantomjs/downloads``  
  
2. Download it on your system  and untar it wherever you want, let's say `C:\Program Files\phantomjs-1.9.7-windows`  
  
3. Add `C:\Program Files\phantomjs-1.9.7-windows` to the PATH environment variable (user or system, whatever)  
  
4. Open a command prompt and execute the binary with the `-v` option to check that everything works  
    ``phantomjs -v``  
    ``1.9.7``