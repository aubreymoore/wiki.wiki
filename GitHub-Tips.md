## How to avoid authentication when pushing to GH:

Try this:
```
git config --global credential.helper store
```
You will need to put in your username/password the first time you push after this; after that git will remember both indefinitely.
