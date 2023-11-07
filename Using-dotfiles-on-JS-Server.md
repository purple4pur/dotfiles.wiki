## Paths

These should be set in `~/.tcshrc` .

```tcsh
setenv SHARE /share/traffic/<NAME>     # connect among servers, available on all servers
setenv RAI /RaiDriver/engineers/<NAME> # connect PC and server, available only on JS02
```

## Clone/Pull chezmoi Folder

### First-time Setup: Copy & Clone

1. Copy local chezmoi folder to `$RAI/share` (thru winscp)
2. In **JS02** , clone to `$SHARE` and `~` :

   ```tcsh
   cd $SHARE
   git clone /RaiDriver/engineers/<NAME>/share/chezmoi
   cd
   git clone /RaiDriver/engineers/<NAME>/share/chezmoi
   ```
3. In **other servers** , clone from `$SHARE` to `~` :

   ```tcsh
   cd
   git clone /share/traffic/<NAME>/chezmoi
   ```

### Update changes

1. Overwrite `$RAI/share/chezmoi` (thru winscp)
2. In **JS02** :

   ```tcsh
   cd $SHARE/chezmoi
   git pull
   ```

3. In **all servers** :

   ```tcsh
   cd ~/chezmoi
   git pull
   ```