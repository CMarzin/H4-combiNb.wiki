> __NOTE__: Whenever you merge a new PR into develop, try and add it to an [existing](https://github.com/edenspiekermann/rb-occasions/releases/new) or [new Github Release draft](https://github.com/edenspiekermann/rb-occasions/releases). Careful to click `Save Draft` instead of `Publish Release` when your release is still in progress.*

1. Check out latest develop on your machine `git checkout develop && git pull --rebase`
2. Create a new release branch from develop's state: `git checkout -b release/25.5.2` (where 25.5.2 is the exact same Semver range as the currently drafted Github Release)
3. Push the branch and then create a PR on Github which merges the `release/…` branch to `master`
4. After branch is merged, publish the currently drafted release (make sure its target is set to `@master`)

---
* in case you published the release by accident, "Keep Calm & do this to revert the tagging!": 
```
zfhui at dhcp131 in ~RVM_PROJECT_PATH (master)
$ git tag -d 17.10.1
Deleted tag '17.10.1' (was 2d7f67c)

zfhui at dhcp131 in ~RVM_PROJECT_PATH (master)
$ git push origin :17.10.1
To git@github.com:edenspiekermann/rb-occasions.git
 - [deleted]         17.10.1
```