## Checklist
<br>

> ❗️ First, **please take a quick look at [**this checklist**](https://github.com/AF-1/sobras/wiki/Checklist-to-eliminate-common-causes-of-LMS-(plugin)-problems) to eliminate common causes of LMS problems. Thank you.**

<br>

## Where to report problems

You can report your problem

   * on `GitHub` using the `Issue Report template` or

   * in the support thread for the plugin/applet on the `LMS forum` using the `problem report template` below.<br>

Regardless, please *provide as much information as possible in your problem report*. Being too verbose is not a bad thing here.
<br><br>


### GitHub

Each GitHub repository has a section where **issues** (i.e. problems) can be added, discussed, categorized, and fixed. Users can search for (fixed) issues and track the progress of the issue fix using labels.<br><br>If you decide to **create a new issue** on GitHub, ➡️ use the `Issue Report template` ⬅️❗️ in the *issue* section of the plugin's GitHub repository.
<br><br>

### LMS forum

If you prefer to post your problem report on the LMS forum, ️️please ➡️ stick to the `problem report template` *below* ⬅️❗️ to include all **required** information.
<br><br><br>


----------
<br>

# 🔴 Problem report template (LMS forum) 🔴
## What to include in a problem report
<br>

### DESCRIBE THE BUG
A clear and concise description of what the bug is.


<br><br>
### TO REPRODUCE
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error


<br><br>
### EXPECTED BEHAVIOR
A clear and concise description of what you expected to happen.


<br><br>
### VERSION INFO
* LMS version:
* OS (version):
* Plugin or applet version:
* Web skin/controller:     Examples: LMS Default, Material, jivelite (= piCorePlayer, SqueezePlay, Touch, Radio)
* Browser (version):

If the problem occurs with a specific web skin/controller (e.g. Material), please check whether it also occurs when using other web skins/controllers (e.g. LMS default skin).


<br><br>
### LOG EXCERPT
* Add relevant (error) messages from the **LMS server log** (file path at the bottom of *LMS settings* > *Information*). Use the **time stamps** in the log to find messages created around the time your problem occurred.

* If there are no server log error messages, set the **debug level for this plugin** to **info** in *LMS settings* > *Advanced* > *Logging*, **reproduce the problem** and **check the server log** again. If there's still nothing, **repeat** this step with the debug level set to **debug**.

* **Alternatively**, **attach the complete LMS server log file** and don't forget to *add the **time stamp** of when the problem occurred*.

* `Applets`: please check the **log files on the device** that runs the applet:

   * *piCorePlayer* jivelite log file path: `/var/log/pcp_jivelite.log` 

   * SB *Touch* / SB *Radio* log file path: `/var/log/messages`

   > On some devices logs may be cleared after a reboot. You'd need to check them before.

<br><br>
### SCREENSHOTS
If applicable, add screenshots to help explain your problem.


<br><br>
### OTHER FILES
If the issue involves **files created by a plugin**, please **attach those files** as well.<br>
*Example:* sql and xml files created by the *Dynamic Playlist Creator* plugin.

<br><br>
