MySQL Proxy provides possibilities to log and rewrite SQL Querries. As the name suggests, it is used as a [proxy](https://en.wikipedia.org/wiki/Proxy_server) between the application and the database. A good Tutorial and further techniques can be found here.

##MySQL Proxy and Enterprise Architect
Follow these steps to use MySQL Proxy with Enterprise Architect (Tested with Version 12):

1. **Download** the latest release of [MySQL Proxy](https://downloads.mysql.com/archives/proxy/) and extract the archive.
2. Go into the *bin* Folder and **create a file** named *code.lua* - To get started, insert the following lines:
    ```lua
  function read_query(packet)
    if string.byte(packet) == proxy.COM_QUERY then
      print(string.sub(packet, 2))
    end
  end
    ```
    This is a basic logging script that writes all querries to the console output.

3. **Launch MySQL-Proxy** with the the following command:
    ```
  mysql-proxy.exe --proxy-backend-addresses=<Your server adress> --proxy-lua-script=<Full path to the code.lua file>
    ```
  It is important to use the full path to the lua file. A relative path might not work!

4. Create a **new ODBC Datasource**. If not specified, the TCP/IP is `localhost`, the port `4040`. Use your login data and the destination database. Also enter the details specified [here](http://www.sparxsystems.com/enterprise_architect_user_guide/8.0/projects_and_teams/setupmysqlodbcdriver.html) (Allow big results, Matched rows instead of affected rows).

5. Launch Enterprise Architect. Create a **new server connection** (*Connect to Server*). Use *Microsoft OLE DB Provider for ODBC Drivers* similar to the [official documentation](http://www.sparxsystems.com/enterprise_architect_user_guide/8.0/projects_and_teams/connecttomysql.html). Use your new ODBC Source as *data source name* and enter your login information.

6. Everything is set up and should work now.

###Connection String
Another possibility to add the connection in Enterprise Architect is using a connection string like this:
```
<connection name> --- DBType=0;Connect=Provider=MSDASQL.1;Password=<password>;Persist Security Info=True;User ID=< username>;Data Source=<odbc source>;Initial Catalog=<table name>;LazyLoad=1;
```

###Problems and Issues
There might be problems regarding the MySQL ODBC Version. Successfully tested with Version `5.03.04.00`, Problems with Version `5.03.06.00`.