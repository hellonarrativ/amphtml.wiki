```sh
# First time setup
git clone git@github.com:hellonarrativ/amphtml.git
cd amphtml
git remote add upstream https://github.com/ampproject/amphtml.git
git config user.email "example@narrativ.com" (this is needed for CLA signing)

# Pull latest upstream changes
git checkout master
git fetch upstream master
git merge --ff-only upstream/master
git push origin master

# Create feature branch (fill in correct version number below).
# This will be a protected branch -- don't rewrite commit history.
git checkout master
git checkout -b amp-smartlinks-0.1
git push origin amp-smartlinks-0.1

# Create your individual developer branch (fill in correct ticket number below).
git checkout amp-smartlinks-0.1
git checkout -b BAM-0000
git add -u
git commit -m "BAM-0000: Example commit"
# File a PR from hellonarrativ/amphtml:BAM-0000 to hellonarrativ/amphtml:amp-smartlinks-0.1 and merge once approved.

# For maintainers (untested) -- Periodically update feature branch with latest upstream changes.
git checkout amp-smartlinks-0.1
git merge master
git push origin amp-smartlinks-0.1

# When all development is complete file a PR from hellonarrativ/amphtml:amp-smartlinks-0.1 to ampproject/amphtml:master
```





