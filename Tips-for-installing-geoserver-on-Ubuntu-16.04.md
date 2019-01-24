Make sure we're using Oracle Java 8:
~~~~
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer
~~~~
now test which version we have with `java -version`, the output should be:
~~~~
java version "1.8.0_191"
Java(TM) SE Runtime Environment (build 1.8.0_191-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.191-b12, mixed mode)
~~~~

Now we will become root temporarily and create a new user that geoserver will run under and switch to that user and install geoserver:
~~~~
su - root
adduser geoserver
su - geoserver
wget http://sourceforge.net/projects/geoserver/files/GeoServer/2.13.4/geoserver-2.13.4-bin.zip
unzip geoserver-2.13.4-bin.zip
ln -s geoserver-2.13.4 geoserver
~~~~
We created a symlink called 'geoserver' to the current version. Later if we upgrade we just change the symlink to point to the new version.
We also need to edit a few files to enable CORs and disable the X-Frame-Options HTTP header that geoserver sends (so we can use geoserver features from within Iframes and from other domains). Edit the file '~/geoserver/bin/startup.sh'. Change the last line from this:
~~~~
exec "$_RUNJAVA" $JAVA_OPTS $MARLIN_ENABLER -DGEOSERVER_DATA_DIR="$GEOSERVER_DATA_DIR" -Djava.awt.headless=true -DSTOP.PORT=8079 -DSTOP.KEY=geoserver -jar start.jar
~~~~
to this:
~~~~
exec "$_RUNJAVA" $JAVA_OPTS $MARLIN_ENABLER -DGEOSERVER_DATA_DIR="$GEOSERVER_DATA_DIR" -Djava.awt.headless=true -DSTOP.PORT=8079 -DSTOP.KEY=geoserver -Dgeoserver.xframe.shouldSetPolicy=false -jar start.jar
~~~~
We also need to edit '~/geoserver/webapps/geoserver/WEB-INF/web.xml' and uncomment the lines around line 161 from this:
~~~~
   <!-- Uncomment following filter to enable CORS -->
   <!-- <filter>
        <filter-name>cross-origin</filter-name>
        <filter-class>org.eclipse.jetty.servlets.CrossOriginFilter</filter-class>
   </filter> -->
~~~~
to this:
~~~~
   <!-- Uncomment following filter to enable CORS -->
   <filter>
        <filter-name>cross-origin</filter-name>
        <filter-class>org.eclipse.jetty.servlets.CrossOriginFilter</filter-class>
   </filter>
~~~~
and also around lines 177 from this:
~~~~
   <!-- Uncomment following filter to enable CORS -->
   <!-- <filter-mapping>
      <filter-name>cross-origin</filter-name>
      <url-pattern>/*</url-pattern>
    </filter-mapping> -->
~~~~
to this:
~~~~
   <!-- Uncomment following filter to enable CORS -->
    <filter-mapping>
      <filter-name>cross-origin</filter-name>
      <url-pattern>/*</url-pattern>
    </filter-mapping>
~~~~
Once we've done these tweaks we can exit from the geoserver user back to root.
~~~~
exit
~~~~

Now while we are still root, lets create a systemd startup file for geoserver. Using your editor of choice (mine is jstar :) create a file called '/etc/systemd/system/geoserver.service' which contains the following:
~~~~
[Unit]
Description=GeoServer Map Daemon
After=network.target auditd.service postgresql.service

[Service]
WorkingDirectory=/home/geoserver/geoserver/bin
ExecStart=/home/geoserver/geoserver/bin/startup.sh
Restart=always
User=geoserver
Group=geoserver
Environment=GEOSERVER_HOME=/home/geoserver/geoserver

[Install]
WantedBy=multi-user.target
~~~~
This file will allow systemd to start the service and keep it running (restart it) if it breaks. We should enable the service and start it:
~~~~
systemctl daemon-reload
systemctl enable geoserver
systemctl start geoserver
ps ax |grep java| grep geoserver
~~~~
If all is well you should see the java process running (something like this):
~~~~
22060 ?        Ssl    8:17 java -Xbootclasspath/a:/home/geoserver/geoserver/webapps/geoserver/WEB-INF/lib/marlin-0.7.5-Unsafe.jar -Dsun.java2d.renderer=org.marlin.pisces.MarlinRenderingEngine -DGEOSERVER_DATA_DIR=/home/geoserver/geoserver/data_dir -Djava.awt.headless=true -DSTOP.PORT=8079 -DSTOP.KEY=geoserver -Dgeoserver.xframe.shouldSetPolicy=false -jar start.jar
~~~~

TBC


