# General Instruction
This is a customizable configuration file for the Zenvisage system. It's consumed in the runtime so users do not need to rebuild the system in order the change to take effect.

# Description of Each Parameter
* username: Username of the postgres database used for Zenvisage.<br>
* password: Password of the postgres database.<br>
* postgresport: The port where the database is running on.<br>
* port: The port where the server will be running on.<br>
* metatable: The postgres table name defined to store the metatable. A metatable will hold the summary of each column of each table. This can be taken advantage in the later visualization. Details can be seen in the postgres. <br>
* metafilelocation: The postgres table name defined to store the file location of each data file. Details can be seen in the postgres. <br>
* logger: A boolean value to indicate whether to enable the logger or not. This log is used by the front-end to show the stages of visualization.<br>
* querieslog: A boolean value to indicate whether to enable the querieslog or not. This log is used by the back-end to record the ZQL queries.<br>
* loginavailable: A boolean value to indicate whether to enable user login or not.<br>
* default_uname: Default username for Zenvisage users.<br>
* default_pass: Default password for Zenvisage users.<br>
 