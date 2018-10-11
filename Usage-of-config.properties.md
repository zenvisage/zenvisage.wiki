# General Instruction
This is a customizable configuration file for the Zenvisage system. It is read in during runtime so users do not need to rebuild the system in order the change to take effect. The configuration file is located at: `src/main/resources/config.properties`.

# Configuration Properties Description
## username
* Username of the postgres database used for Zenvisage.
* Example: "postgres". _This is a required field_.
## password
* Password of the postgres database.
* Example: "zenvisage". _This is a required field_.
## postgresport
* The port where the database is running on.
* Default setting: "5432".
## port
* The port where the server will be running on. The web application will be running on `localhost:<port>`.
* Example: "8080". _This is a required field_.
## metatable
* The postgres table name defined to store the metatable. A metatable will hold the summary of each column of each table. This can be taken advantage in the later visualization. Details can be seen in the postgres.
* Example: "zenvisage_metatable". _Should not change after the first population of postgres_.
## metafilelocation
* The postgres table name defined to store the file location of each data file. 
* Example: "zenvisage_metafilelocation". _Should not change after the first population of postgres_.
## logger
* A boolean value to indicate whether to enable the logger or not. The logger records every event triggered by a user's frontend interaction, resulting in a `<date>.log` file.
* Default setting: false. The logger is disabled.
## querieslog
* A boolean value to indicate whether to enable the queries log or not. This log is used by the back-end to record the ZQL queries.
* Default setting: false. The querieslog is disabled.
## loginavailable
* A boolean value to indicate whether to enable user login or not. Login features are useful for multi-user systems (e.g., running Zenvisage on a server), but not essential for local single user scenario.
* Default setting: false. Login is disabled.
## default_uname
* Default login username for Zenvisage users.
* Default setting: "". If left empty, no admin user will be created, users can proceed to create their own accounts using the frontend login panel. 
## default_pass
* Default password for Zenvisage users.
* Default setting: "". If left empty, no admin user will be created, users can proceed to create their own accounts using the frontend login panel. 
 