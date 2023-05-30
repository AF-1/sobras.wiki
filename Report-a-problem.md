## First checks

- Are you using the [**latest LMS version**](https://downloads.slimdevices.com/nightly/)? If not, please update and see if the problem persists.

- Does this [plugin's **GitHub repository**](https://github.com/AF-1/) have a ***FAQ*** section? If so, please skim the questions to see if your question is answered there.

- Has this problem been reported and fixed before? Please search (the *support thread* for this plugin on) the *LMS forum* **and** the ***old* issues** section of the [plugin's **GitHub repository**](https://github.com/AF-1/).

- Does LMS have read/write permissions (755) for folders it needs to access? If not, try setting the correct permissions. Or try to mount your network share with NFS.

- If the problem occurs with a specific web skin/controller (e.g. Material), please check whether it also occurs when using other web skins/controllers (e.g. LMS default skin).

<br><br><br>

## Where to report problems

You can report your problem on GitHub or on the LMS forum.<br>

Regardless, please **provide as much information as possible in your problem report**.

⚠️ The **information required for quick troubleshooting** can be found either in the *GitHub Bug Report template* or in the *problem report template below*. Being too verbose is not a bad thing here.
<br><br>


### GitHub

Each GitHub repository has a section where **issues** (i.e. problems) can be added, discussed, categorized, and fixed. Users can search for (fixed) issues and track the progress of the issue fix using labels.

⚠️ When you decide to **create a new issue** on GitHub, you need to ➡️ use the **Bug Report *template*** ⬅️❗️ in GitHub's issue section which will show you what kind of information to include.
<br><br>

### LMS forum

⚠️ If you prefer to post your problem report on the LMS forum, ️️you need to ➡️ use the **problem report template *below*** ⬅️❗️ to include all **required** information.
<br><br><br>


----------
<br>

# 🔴 Problem report template 🔴
## What information to include in a problem report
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
### LOG EXCERPT
* Add relevant (error) messages from the **LMS server log** (file path at the bottom of *LMS settings* > *Information*). Use the **time stamps** in the log to find messages created around the time your problem occurred.

* If there are no server log error messages, set the **debug level for this plugin** to **info** in *LMS settings* > *Advanced* > *Logging*, **reproduce the problem** and **check the server log** again. If there's still nothing, **repeat** this step with the debug level set to **debug**.

* **Alternatively**, **attach the complete LMS server log file** and don't forget to *add the **time stamp** of when the problem occurred*.



<br><br>
### OTHER FILES
If the issue involves **files created by a plugin**, please **attach those files** as well.<br>
*Example:* sql and xml files created by the *Dynamic Playlist Creator* plugin.



<br><br>
### VERSION INFO
* LMS version:
* OS (version):
* Plugin version:
* Web skin/controller:     Examples: LMS Default, Material, jivelite (= piCorePlayer, SqueezePlay, Touch, Radio)
* Browser (version):



<br><br>
### SCREENSHOTS
If applicable, add screenshots to help explain your problem.
<br><br>
