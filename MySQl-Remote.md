1. Install MYSQL Remote Db while install mySql Db in your machine.
2. open Remote terminal and enter below command:
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password' WITH GRANT OPTION;
 FLUSH PRIVILEGES;
3. Check the remote connection.


**Still Now working do the below changes:**
======================================
If it's a Windows system, you can find it in the MySQL installation directory, usually something like C:\Program Files\MySQL\MySQL Server 5.5\ and the filename will be my.ini.

Change line

 bind-address = 127.0.0.1
to

 #bind-address = 127.0.0.1