# Implementing Standards

SkryeScript implements a few basic standards for handling common output such as logs, temp files, persistent script data, and results.

These standards are outlined in this section and included inside of the default script/function templates.

If you do not already have standards it is recommended that you begin utilizing these to handle your logging, results output, and notifications for all new scripts in order to ensure consistency when scripting.

#Standardized Logging & Alerting

SkryeScript comes bundled with a number of scripts, templates, and functions that you can implement into your scripting workflows to handle logging, error handling, user output/notification, and alerting.  These can be accessed via the New Script and New Function template buttons. Furthermore, SkryeScript integrates with these functions via the “Logs” and “Results” pane, enabling you to pull up logs and results from a nicely organized GUI.


INITIALIZE-SCRIPT : Master function that globally defines the following functions:

DEPLOY-DIRECTORIES :  Deploys/verifies consistent folder structure for all scripts

INITIALIZE-LOGFILE:   Automatically creates and names log files using the above folders

RECORD-EVENT:   Handles all user notification, logging, and alerting functions


Source files and additional project files can be found in [the Initialize-Script Github repository.](https://github.com/justin-brazil/Initialize-Script)
