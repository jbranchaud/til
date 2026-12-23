# Reset Folder Access Policy For An App

I get barraged all time with system modals on macOS of app's requesting access
to and permissions for various things. They are often things that app doesn't
actually need access to, so I get in a bad habit of quickly declining them.

This happened with Herdr recently. I tried to run a `cp
~/Downloads/some-file.json ./` from the terminal in Herdr. macOS doesn't give
Herdr default access to the _Downloads_ folder, so it prompts me to grant that
permission. I reflexively hit _Deny_ and now none of the processes running in
Herdr can interact with the Downloads folder.

There is no option in the _Privacy & Security_ section of _System Preferences_
to undo that. At least not that I can find. Instead, what I had to do was
manually reset that access policy from the terminal.

```bash
❯ tccutil reset SystemPolicyDownloadsFolder dev.herdr.core
Successfully reset SystemPolicyDownloadsFolder approval status for dev.herdr.core
Successfully reset SystemPolicyDownloadsFolder approval status for dev.herdr.core
```

Then I needed to restart the `herdr-core` process.

```bash
❯ pkill herdr-core
```

Now I can retry an action that interacts with the _Downloads_ folder. macOS will
prompt me anew for that access. This time I make sure to grant it.

I don't know of official documentation on all the system access policies that
can be controlled with this. I was able to list a few other useful ones with
`strings`:

```bash
❯ strings -a /System/Library/PrivateFrameworks/TCC.framework/Support/tccd \
  | grep -oE 'SystemPolicy[A-Za-z]+' | sort -u
SystemPolicyAllFiles
SystemPolicyAppBundles
SystemPolicyAppData
SystemPolicyDesktopFolder
SystemPolicyDeveloperFiles
SystemPolicyDocumentsFolder
SystemPolicyDownloadsFolder
SystemPolicyNetworkVolumes
SystemPolicyRemovableVolumes
SystemPolicySysAdminFiles
```

See `man tccutil` for more details.
