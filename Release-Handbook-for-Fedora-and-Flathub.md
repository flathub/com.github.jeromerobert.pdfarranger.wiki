This information is probably only relevant to me.

***

# Setup terminal with environment variable

```
export newver=1.9.2
tilix --new-process &
exit
#newline
```

# Fedora

```
cd ~/fedora-scm/pdfarranger
git checkout main
git remote update
# you may want to pull at this point
rpmdev-bumpspec -n $newver -c "Update to $newver" *.spec
#edit message
spectool -g *.spec
fedpkg local
fedpkg new-sources pdfarranger-$newver.tar.gz
# if "Request is unauthorized.": kinit
git add *.spec
git commit -m "Update to $newver"
git push
fedpkg build
```

```
git checkout f38 && git merge main && git push && fedpkg build
git checkout f37 && git merge main && git push && fedpkg build
```

Submit update via bodhi web, add all builds. (rawhide/main doesn't need bodhi)
-> Remember to add bugs

Preview autochangelog:
```
rpmautospec generate-changelog
```

# Flatpak
Update to "main" requested but currently not possible
```
cd ~/git/com.github.jeromerobert.pdfarranger
git remote update
git checkout master
git pull origin master
git checkout -b update-$newver
git --git-dir=../pdfarranger/.git/ log -n1
vim com.github.jeromerobert.pdfarranger.yaml
# Change version and commit hash and 
# maybe also update pikepdf, shared-modules
# git submodule update --remote --merge
# -> New: Update all modules including PDF Arranger using the two scripts
flatpak-builder --repo=repo --force-clean build-dir/ com.github.jeromerobert.pdfarranger.yaml 
git add com.github.jeromerobert.pdfarranger.yaml
git commit -m "Update to $newver"
git push -u origin update-$newver

# wait for flathubbot to build
# Rebase and push or use GH-Button
```

In case you want to install from the local repository:
```
flatpak --user remote-add --no-gpg-verify pdfarranger-local repo
flatpak --user install pdfarranger-local com.github.jeromerobert.pdfarranger
```
