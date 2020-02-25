**[git-clone](https://git-scm.com/docs/git-clone)** - Clone a repository into a new directory. \
We use this to download OpenVPN installer.
```
git clone https://github.com/Bibi40k/OpenVPN-on-FreeNAS-in-iocage.git
Cloning into 'OpenVPN-on-FreeNAS-in-iocage'...
remote: Enumerating objects: 122, done.
remote: Counting objects: 100% (122/122), done.
remote: Compressing objects: 100% (81/81), done.
remote: Total 204 (delta 68), reused 89 (delta 40), pack-reused 82
Receiving objects: 100% (204/204), 58.92 KiB | 635.00 KiB/s, done.
Resolving deltas: 100% (104/104), done.
```

**[git-branch](https://git-scm.com/docs/git-branch)** - List, create, or delete branches. \
We use this to list all branches named after FreeNAS versions (11.2, 11.3, etc.)
```
git branch -a
  11.2
* 11.3
  master
  remotes/origin/11.2
  remotes/origin/11.3
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
(END)
```

**[git-checkout](https://git-scm.com/docs/git-checkout)** - Switch branches or restore working tree files. \
We use this to switch to branch that contains installer compatible with your FreeNAS version (11.2, 11.3, etc.)
```
git checkout 11.3
Switched to branch '11.3'
Your branch is up to date with 'origin/11.3'.
```

**[git-pull](https://git-scm.com/docs/git-pull)** - Fetch from and integrate with another repository or a local branch. \
We use use this to get latest version of the script.
```
git pull
Already up to date.
```