### SOAPPY Attribute Error

There is a problem in soappy library that raises an exception <br>

### Fix 
In SOAPPY Folder find Utility.py<br/>

here's what i did to fix this issue <br/>
Index: Utility.py<br/><br/>
--- Utility.py (revision 1498)<br/>
+++ Utility.py (working copy)<br/>
@@ -14,7 +14,7 @@<br/>
ident = "$Id$"<br/>
remove => import sys, types, httplib, urllib, socket, weakref<br/>
add this => import sys, types, httplib, urllib, socket, weakref, ssl<br/>
from os.path import isfile<br/>
from string import join, strip, split<br/>
from UserDict import UserDict
@@ -139,9 +139,7 @@<br/>
def connect(self):<br/>
sock = TimeoutSocket(self.timeout)<br/>
sock.connect((self.host, self.port))<br/>
remove => realsock = getattr(sock.sock, '_sock', sock.sock)<br/>
remove => ssl = socket.ssl(realsock, self.key_file, self.cert_file)<br/>
remove => self.sock = httplib.FakeSocket(sock, ssl)<br/>
add this => self.sock = ssl.wrap_socket(sock, self.key_file, self.cert_file)<br/>
def urlopen(url, timeout=20, redirects=None):<br/>