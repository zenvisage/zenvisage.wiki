__1.  I'm performing an action on the webpage, but I see that the blue loading button keeps rotating.__

Check the command line that was used for and see if there are any errors.

__2. After data uploading, I'm getting a "java.lang.OutOfMemoryError: GC overhead limit exceeded" error on the command line.__

The dataset you are uploading is too large for the Java application, please rerun Zenvisage with the script [LMemRun.sh](https://github.com/zenvisage/zenvisage/blob/master/LMemRun.sh) (run ``bash LMemRun.sh``).

__3. After performing several actions, I'm getting the error "org.postgresql.util.PSQLException: FATAL: sorry, too many clients already".__ 

You should try restarting Zenvisage. If this problem persists, please restart Postgres using the command:
```sudo /etc/init.d/postgresql restart```