Install gh2md:
* git clone https://github.com/mattduck/gh2md
* if needed, install python: brew install python
* sudo python3 setup.py install
* create a new personal access token (settings > developer settings > personal access tokens) with full 'repo' rights: https://github.com/settings/tokens
* export GITHUB_ACCESS_TOKEN=mytoken
* gh2md WEKIT-ECS/MIRAGE-XR NewChangeLog.md   

or use GH client:

* brew install gh
* create new personal access token, minimum required scopes are 'repo', 'read:org', 'workflow': (settings > developer settings > personal access tokens) with full 'repo' rights: https://github.com/settings/tokens
* gh issue list --limit 1000 --state closed | tr '\t' ',' > ~/Documents/denkfabrik/wekitecs/mirage/changelog-issues-closed.csv
* gh pr list --limit 1000 --state closed | tr '\t' ',' > ~/Documents/denkfabrik/wekitecs/mirage/changelog-pr-closed.csv
