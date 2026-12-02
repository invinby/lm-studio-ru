This patch adds Russian translations for hard-coded labels and date formats in LM Studio.

[Русский](README.md) · **English**

## Install or roll back

Quit LM Studio completely, including its system tray icon. Run `install.cmd`, reopen the app, and select Russian in its settings. To roll back, quit the app again and run `restore.cmd` to restore the original bundle from its backup.

## Requirements

Windows and LM Studio build `0.4.26+4`. The installer uses the Node.js runtime shipped with LM Studio. If that runtime is missing, install Node.js 22 or later.

## Limitations

The patcher checks the build version and the SHA-256 hash of the original bundle. It stops if either value differs from the expected one. Model documentation, system dialogs, and some experimental panels may remain in their original language.

[Apache 2.0 license](LICENSE).
