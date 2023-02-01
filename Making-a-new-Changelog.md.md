Install gh2md:
* git clone https://github.com/mattduck/gh2md
* if needed, install python: brew install python
* sudo python3 setup.py install
* create a new personal access token (settings > developer settings > personal access tokens) with full 'repo' rights: https://github.com/settings/tokens
* export GITHUB_ACCESS_TOKEN=mytoken
* gh2md WEKIT-ECS/MIRAGE-XR NewChangeLog.md   