Ready-to-use

[Download OpenFire](https://drive.google.com/open?id=0B37FK_YH00pTVi1Bd0dIZzlnSTA)

* Extract the files


* Windows edit `openfire.bat` put `set EXE4J_JAVA_HOME=C:\YOUR\JAVA\32bit\PATH` and run `openfire.bat`

* Linux run `openfire/bin/openfire start`


***

go to url:

    http://localhost:9090

login as

user: admin

password: admin

***

change xmpp.domain

go to url:

    http://localhost:9090/server-properties.jsp

- find xmpp.domain
- set xmpp.domain to your public ip
- Save
- Restart OpenFire