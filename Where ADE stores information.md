# Where ADE stores the information it has processed

ADE creates a summary of the Linux log which it processes and stores
the summary of the Linux logs in multiple places.

![Structure of ADE](https://github.com/openmainframeproject/ade/wiki/images/Structure_ADE.jpg)

### ADE results from analyze
ADE writes the xml results (output) to
the file system. The xml results are written to different
directories organized by system name and time period (day). 

To find the results for a specific date (period) - helpful when you are unsure as to when the problem started

- Go to the output directory you specified in setup.props
- Go to the system name which contains the systems of interest
- Go to the date of interest
- Select the index.xml file and examine the results using a web browser

To find the results for a specific hour (interval)
- Go to the output directory you specified in setup.props&nbsp;ade.analysisOutputPath
- Go to the system name which contains the systems of interest
- Go to the date of interest
- Go to sub directory intervals
- Determine which interval_nnn.xml to use
with the following formula ( convert the time to 24 hour clock,
multiply the hours time 60 and add the minutes, divide the result by 10
and subtract 1 from the results to get the correct nnn value)
- Select the interval_nnn.xml file and examine the results using a web browser

For more details see 
<a href="http://openmainframeproject.github.io/ade/directory.html">How the ADE output is organization - Directory Structure</a><br>

### ADE information summarized in database

ADE
stores control information and summaries of the logs in a JDBC
compliant network database which is defined in the setup.props file by <code>ade.databaseUrl</code>. 
The tables are defined in <span style="text-decoration: underline;">org.openmainframe.ade.impl.dataStore.Sql.java</span> . 
The following information is stored in the database
<table style="text-align: left; width: 80%;" border="3" cellpadding="2" cellspacing="2"><tbody><tr><td><span style="font-weight: bold;">Table Name</span></td><td><span style="font-weight: bold;">Information Stored in Table</span></td></tr><tr><td>MESSAGE_IDS</td><td>key to link similar messages together for analysis</td></tr><tr><td>COMPONENT_IDS</td><td>component name extracted from log <br>ADE uses component id to partition the populate of message strings into smaller groups<br>the
message string from a component is compared with other message strings
from that same component to find similar messages that should be
assigned the same message id</td></tr><tr><td>TEXT_CLUSTERS</td><td>contains
the message strings which have been group together and is used to
determine what&nbsp; message id a new message string should have</td></tr><tr><td></td><td></td></tr><tr><td>SOURCES</td><td>contains the name of the Linux system extracted from the Linux log</td></tr><tr><td>GROUPS</td><td>contains the name of the model group to which different Linux systems have been assigned</td></tr><tr><td>RULES</td><td>contains the rules which are used &nbsp;to assign a Linux system to a model group</td></tr><tr><td></td><td></td></tr><tr><td>MODELS</td><td>describes the model created during training<br>includes when the model was created and the time period included in the model<br>points to the file stored in the file system that contains the details of system behavior identified during training</td></tr><tr><td></td><td></td></tr><tr><td>PERIODS</td><td>contains information about a time period - usually a day<br>defines the start and end time for&nbsp;period</td></tr><tr><td>PERIOD_SUMMARIES</td><td>contains information about the type of information available (summary_type_interval) specified in flowlayout.xml</td></tr><tr><td>INTERVALS</td><td>contains information about an interval - time slice within a period<br>defines the start and end time for the interval</td></tr><tr><td></td><td></td></tr><tr><td>MESSAGE_SUMMARIES</td><td>contains a summary that describes each message id issued during an interval</td></tr><tr><td>ANALYSIS_RESULTS</td><td>contains a summary of each interval analyzed </td></tr></tbody></table>

### Summary of Expected behavior stored in file system

There are two types of expected behavior stored in the filesystem:
- A summary of the expected behavior of a model group is stored in a .bin
file in the models subdirectory. For the default flowlayout.xml,
the .bin files are stored in output/model/event_log_model_n.bin.
- A summary of the
periodicity of the monitored Linux system is stored in a .ser file with
the output from analyze. The file is created during analyze to
track when messages are issued. 
This information is used to determine if messages are periodic.
