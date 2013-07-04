1. Install nodejs and npm.
2. Download the software or clone it using git.
3. From the pump source directory run "npm install -g" to install pump globally. It will be placed in /usr/local/bin.
4. Choose what type of database you want to use. MongoDB and LevelDB are good choices unless you have lots of ram, then you might want to use Redis, which keeps everything in memory.
5. Pick the databank driver that you need and install that. You will also need to install the database itself unless you are using disk or leveldb drivers. Disk mode is not recommended for production use. See the http://pump.io homepage for details on installing the driver. 
6. Copy the example pump.io.json to /etc/pump.io.json and adjust the database settings. If you cannot place it here, use the -c flag.
7. Type "pump" at the command line to start the pump server, then visit the host/port you configured in your web browser to start pumping!

Once you have started to follow users on other instances you should not change the database. If you do, it is recommended to run off a new domain name.

See Also

http://pump.io
http://whird.jpope.org/2013/03/27/pump/