This information is probably only relevant to me.

***

# Fedora

```
export newver=1.X.Y
cd ~/fedora-scm/pdfarranger
git switch main
git remote update
# you may want to pull at this point
rpmdev-bumpspec -n $newver *.spec  # Or edit manually
spectool -g *.spec
fedpkg local
fedpkg new-sources pdfarranger-$newver.tar.gz
# if "Request is unauthorized.": kinit
git add *.spec
git commit -m "Update to $newver"  # remember this uses rpmautospec
git push
fedpkg build
```

```
git switch f40 && git merge main && git push && fedpkg build
git switch f39 && git merge main && git push && fedpkg build
```

Submit update via bodhi web, add all builds. (rawhide/main doesn't need bodhi)
-> Remember to add bugs

Preview autochangelog:
```
rpmautospec generate-changelog
```

Autochangelog specifics: https://docs.pagure.org/Fedora-Infra.rpmautospec/autochangelog.html

# Flatpak
Branch name change to to "main" requested but currently not possible.

This is now all automated through GHA and dependabot, just review and merge (rebase) the PRs.


In case you want to build locally and install from the local repository:
```
flatpak-builder --repo=repo --force-clean build-dir/ com.github.jeromerobert.pdfarranger.yaml 
flatpak --user remote-add --no-gpg-verify pdfarranger-local repo
flatpak --user install pdfarranger-local com.github.jeromerobert.pdfarranger
```

Useful for debugging, bash in a flatpak container:
```
flatpak run -d --command=bash com.github.jeromerobert.pdfarranger
flatpak run --command=bash com.github.jeromerobert.pdfarranger
```

I think -d is the debugging flag which runs the Sdk version of the runtime and without -d it runs in the regular runtime.
