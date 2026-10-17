A deep link is available to configure the user avatar:
```
wekit://avatar?id=abcd
```

Hereby, `id` should be the GUID on the lxr server. For example,
```
wekit://avatar?id=fridolin
```

[Here](Avatars) is a list of avatars.

# loading activities per deeplink

```
wekit://load?activity=07aa86d7-6f1e-4b0d-b0a5-fe6fdeb11248
```

# new activity per deeplink

```
wekit://new
```

# Redirects on the web

Not all apps allow for these deep links, so we have set up redirects from our regular web server.

This one loads an activity (make sure you have a valid ID, otherwise it gets stuck!):
```
https://repository.wekit-ecs.com/deeplink/?activity=07aa86d7-6f1e-4b0d-b0a5-fe6fdeb11248
https://repository.wekit-ecs.com/deeplink/?activity=c1a17e59-6b43-4f01-9bcf-13df0b2a6a2e
https://repository.wekit-ecs.com/deeplink/?activity=79108c4a-fe42-432d-94cb-06c5a3e9c41b
```

This one configures the personal avatar:
```
https://repository.wekit-ecs.com/deeplink/?avatar=fridolin
https://repository.wekit-ecs.com/deeplink/?avatar=benedikt
https://repository.wekit-ecs.com/deeplink/?avatar=mikhail

```

This one should work, but seems broken somehow: 
```
https://repository.wekit-ecs.com/deeplink/?new=
```