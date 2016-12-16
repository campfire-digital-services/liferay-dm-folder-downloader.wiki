## Topic - Download action is not displayed in file actions popup menu.

### Affected Products

* Liferay Portal 6.2 EE SP14 (6.2.10.15)

### Symptoms

* Download action is not displayed in file actions popup menu.
* Lifeay Portal JVM system properties is missing expected system property "liferay.dl.folder.actions.menu.ext"
* Liferay Portal is hosted by JBoss application server.


### Solution(s)

#### 1/ Create Liferay Portal system exception properties file "system-ext.properties"

Create or edit file LIFERAY_HOME/tomcat/lib/ext/system-ext.properties and add or update property "liferay.dl.folder.actions.menu.ext".

e.g.

``
liferay.dl.folder.actions.menu.ext=download_folder_zip,
``

NOTE: Solution contributed by Jürgen Troschke <juergen.troschke@zit-bb.brandenburg.de>.


#### 2/ Disable custom hook servlet load during startup.

Edit file HOOK-PLUGIN/WEB-INF/web.xl and change value of element "load-on-startup" to "-1".

e.g.



       <servlet>

             <servlet-name>Startup Servlet</servlet-name>

             <servlet-class>au.com.permeance.liferay.portal.documentlibrary.servlet.DownloadFolderZipStartupServlet</servlet-class>

             <load-on-startup>-1</load-on-startup>

       </servlet>



NOTE: Solution contributed by Jürgen Troschke <juergen.troschke@zit-bb.brandenburg.de> and Frank Hoffmann <frank.hoffmann@zit-bb.brandenburg.de>.