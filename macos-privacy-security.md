# macos privacy & security

Get app bundle id:

```sh
osascript -e 'id of app "Cursor"'
com.todesktop.230313mzl4w4u92
```

If an app was previously denied and isn't asking again, you can reset its TCC status via terminal to force a new permission dialogue.

eg:  

```sh
tccutil reset SystemPolicyDownloadsFolder com.todesktop.230313mzl4w4u92 # re-ask about Downloads folder for cursor
tccutil reset SystemPolicyAppData so.stencil.tern # re-ask about reading data from other apps for tern
tccutil reset AppleEvents com.t3tools.t3code # reset Automation permissions, including System Events, for T3 Code
```

To get id bundle of Tern.app:
```
defaults read '/Applications/Tern.app/Contents/Info' CFBundleIdentifier
```
