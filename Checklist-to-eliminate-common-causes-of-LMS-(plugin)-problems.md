- ❗️ Does the **GitHub repository** of the plugin/applet in question have a `FAQ` section? If so, please skim the questions to see if your question is answered there.

- ❗️ Has this problem been `reported before?`<br>Please search the *support thread* on the **LMS forum** + the **<u>closed</u> issues** section of the *GitHub repository*.

- ❗️ Does the **GitHub repository** list any requirements? Is support or compatibility limited to specific firmware, app or pCP versions?

- ❗️ Have you tried the most frequently recommended tips?
    - Server restart
    - Wiping your LMS database (`Clear library and rescan everything`)
    - ❗️ ➡️ Updating to the [**latest *Stable Nightly Build* version**](https://lyrion.org/lms-server-repository/) of LMS to see if the problem persists
    - Updating to the latest *plugin/applet* version
    - Un- and then reinstalling the plugin or applet
    - Clearing your browser cache and reloading the page if your issue is related to web skins

- If the `server log` has error messages that include _“can't access/create“:_ Does LMS have read/write permissions (755) for folders it needs to access? If not, try setting the correct permissions. If you're mounting a network share, try to mount it with NFS instead of Samba.<br>

- You see a `Bad repository [URL to a plugin's repo update file] - 404 Not Found` error message at the top of the *LMS* > *Settings* > *Manage Plugins* page.<br>The URL of the repository may have changed or no longer exists. You can correct or remove it in the **Additional Repositories** section at the bottom of the page.

- If the problem concerns **local library tracks**, have you checked the tags of the corresponding audio files? For example: Do they have MusicBrainz ID tags? Does removing some tags (of a test track) solve the problem?

- If tracks from a media folder you deactivated (but didn't delete) reappear after a full rescan: check whether a stored playlist elsewhere in your library still references those files. LMS re-adds tracks it finds via a playlist regardless of whether their folder is an active media folder.

- If two tracks show linked/identical play count, rating or other statistics: check whether they share the same MusicBrainz Track ID (`musicbrainz_id` in the `tracks` table). LMS can treat same-MBID tracks as related, which may cause their statistics to appear linked or fail to reconnect correctly after a rescan.
