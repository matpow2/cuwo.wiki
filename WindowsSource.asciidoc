*The following section will guide your through getting cuwo up and running in Windows.*

1. Either checkout the cuwo project from GitHub, or download a zip file of the project.

2. Extract the zip file's contents to your desired location.

3. Install http://www.python.org/download/releases/2.7.5/[Python 2.7.5]
* For 32 bit systems, use: http://www.python.org/ftp/python/2.7.5/python-2.7.5.msi[python-2.7.5.msi]
* For 64 bit systems, use: http://www.python.org/ftp/python/2.7.5/python-2.7.5.amd64.msi[python-2.7.5.amd64.msi]

4. Install http://sourceforge.net/projects/pywin32/files/pywin32/Build%20218/[pywin Build 218]
* For 32 bit systems, use: http://sourceforge.net/projects/pywin32/files/pywin32/Build%20218/pywin32-218.win32-py2.7.exe/download[pywin32-218.win32-py2.7.exe]
* For 64 bit systems, use: http://sourceforge.net/projects/pywin32/files/pywin32/Build%20218/pywin32-218.win-amd64-py2.7.exe/download[pywin32-218.win-amd64-py2.7.exe]

5. Install http://twistedmatrix.com/trac/wiki/Downloads[Twisted] 
* For 32 bit systems, use: http://twistedmatrix.com/Releases/Twisted/13.1/Twisted-13.1.0.win32-py2.7.msi[Twisted-13.1.0.win32-py2.7.msi]
* For 64 bit systems, use: http://twistedmatrix.com/Releases/Twisted/13.1/Twisted-13.1.0.win-amd64-py2.7.msi[Twisted-13.1.0.win-amd64-py2.7.msi]

6. Install https://pypi.python.org/pypi/zope.interface/4.0.5[zope.interface 4.0.5]
* For 32 bit systems, use: https://pypi.python.org/packages/2.7/z/zope.interface/zope.interface-4.0.5.win32-py2.7.exe#md5=0fe8cccbbc244a23bbce79ba133f0405[zope.interface-4.0.5.win32-py2.7.exe]
* For 64 bit systems, use: https://pypi.python.org/packages/2.7/z/zope.interface/zope.interface-4.0.5.win-amd64-py2.7.exe#md5=45770c7e5123674b8f39eba75d8386b9[zope.interface-4.0.5.win-amd64-py2.7.exe]

7. You can either edit your environment variable to allow you to launch python by typing in cmd, or you can edit the +run_server.bat+ and/or +run_mitm.bat+ file in your cuwo folder to look like this: 
* run_server.bat: +C:\Python27\python -m cuwo.server+  
* run_mitm.bat: +C:\Python27\python -m cuwo.mitm+  
* This assumes that Python 2.7 installed in +C:\Python27+ (which is the default installation path).

8. If you want to run the MITM server, you need to edit your server.exe (that came with Cube World) to accept connections on port 12346 instead of 12345 (which is the default).  To do this, open your server.exe in a hex editor such as http://mh-nexus.de/en/hxd/[HxD], and find the integer "12345" (+30 39+ in hex) and change it to "12346" (+3A 30+ in hex).

9. Run +run_server.bat+ or +run_mitm.bat+ and enjoy!
* If you run the batch file and it opens and immediately closes, click Start, run +cmd+, navigate to the folder where you extracted the cuwo files, and run +run_server.bat+ or +run_mitm.bat+ from the command prompt to see what errors it gives.

10. If you have any issues, come to #cuwo on espernet IRC.