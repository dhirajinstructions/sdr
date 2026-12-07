# AI Permissions

Apply the read and edit rules independently. If both apply, confirmation covers only the action the user confirms.

## No Edit Rule

- If a directory contains a file named `noedit`, do not edit the directory or its contents, create files there, or delete anything from it. You may read its contents unless the `.noread` rule applies.
- If the user requests one of these changes, explain the `noedit` rule and get confirmation first.

## No Read Rule

- If a directory name ends in `.noread`, do not read its contents.
- If the user specifically asks to read its contents, get confirmation before reading.
