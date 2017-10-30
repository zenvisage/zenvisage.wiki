__1.  I'm performing an action on the webpage, but I see that the blue loading button keeps rotating.__

Check the command line that was used for and see if there are any errors.

__2. After data uploading, I'm getting a "java.lang.OutOfMemoryError: GC overhead limit exceeded" error on the command line.__

The dataset you are uploading is too large for the Java application, please rerun Zenvisage with the script [LMemRun.sh](https://github.com/zenvisage/zenvisage/blob/master/LMemRun.sh) (run ``bash LMemRun.sh``).

__3. After performing several actions, I'm getting the error "org.postgresql.util.PSQLException: FATAL: sorry, too many clients already".__ 

You should try restarting Zenvisage. If this problem persists, please restart Postgres using the command:
```sudo /etc/init.d/postgresql restart```

__4. Can other users see my uploaded datasets?__

If you have uploaded your dataset after signing-in, then other users can't see it. On the other hand, if you had uploaded your dataset without signing-in, then your dataset is considered public, and other users can see it.

__5. When I try to upload my dataset, it fails. What could be the reason?__

There could be various reasons for data upload failing:
- Dataset size is more than 200 MB.
- Dataset has missing values.
- There is a dataset already uploaded in zenvisage with same name. Try changing the name.
- Data types auto-selected by zenvisage, or provided by the user is incorrect. Try uploading your dataset again, and correct the data-types in the window that is displayed after you submit.