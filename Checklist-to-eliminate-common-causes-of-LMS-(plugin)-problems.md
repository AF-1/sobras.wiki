- ❗️ Does the **GitHub repository** of the plugin in question have a ***FAQ*** section? If so, please skim the questions to see if your question is answered there.

- ❗️ Has this problem been reported and fixed before?<br>Please search (the *support thread* for this plugin on) the **LMS forum** + the **<u>closed</u> issues** section of the plugin's *GitHub repository*.

- Are you using the [**latest LMS version**](https://lms-community.github.io/lms-server-repository/)? If not, please update and see if the problem persists.

- If the server log has error messages that include _“can't access/create“:_ Does LMS have read/write permissions (755) for folders it needs to access? If not, try setting the correct permissions. If you're mounting a network share, try to mount it with NFS instead of Samba.<br>

- You see a ***Bad repository [URL to a plugin's repo update file] - 404 Not Found*** error message at the top of the *LMS* > *Settings* > *Plugins* page. Try to remove the corresponding repository url in the **Additional Repositories** section at the bottom of the page.
