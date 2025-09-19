Sentry support has been added to [lxr]((https://github.com/WEKIT-ECS/lxr/) to report log statements to our Sentry.io account, based on the error level that is set.

> [!IMPORTANT]  
> Only the production server (from the master branch) has reporting activated, to avoid running out of quota on Sentry. 

> [!NOTE]  
> The log level is [hard-coded](https://github.com/WEKIT-ECS/lxr/blob/development/cfehome/settings/production.py) to 'errors only'.

The Sentry key is configured as environment variable in the .gitignore'd `.env` file, which is refreshed in the CI pipeline action to be written out into `.env` as part of the deployment step. To change the secret, change the action secret `SENTRY_URL` in github.

The Sentry discovery log is [here](https://wekit-ecs.sentry.io/explore/discover/homepage/?dataset=errors&field=title&field=project&field=user.display&field=timestamp&name=All%20Errors&project=4508416084672512&query=&queryDataset=error-events&sort=-timestamp&statsPeriod=14d&yAxis=count%28%29).

Any encountered error that is new within 24 hours is reported to slack as an automated message to the channel [#server-sentry](https://mirage-community.slack.com/archives/C08DCBS31JN).