# Troubleshooting:

__1.  I'm performing an action on the webpage, but I see that the loading button keeps rotating.__

Check the command line that was used for and see if there are any errors.

__2. After data uploading, I'm getting an error "java.lang.OutOfMemoryError" on the command line.__
The dataset you are uploading is too large for the Java application, please rerun Zenvisage with the script [LMemRun.sh](https://github.com/zenvisage/zenvisage/blob/master/LMemRun.sh) (run ``bash LMemRun.sh``).
