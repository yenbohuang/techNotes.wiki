# Create dba account

```
create user <user name> identified by <password>
grant dba to <user name>
```

See details on <http://dba.stackexchange.com/questions/40562/creating-an-admin-user-in-oracle>

# Check Oracle DB server time

```
SELECT TO_CHAR(SYSDATE, 'MM-DD-YYYY HH24:MI:SS') "NOW"
FROM DUAL;
```

See details on <https://docs.oracle.com/cd/B19306_01/server.102/b14200/functions172.htm>.