The ExperienceManager resides under [https://platform.xr4all.eu/wekit-ecs/mirage-xr/-/tree/master/Assets/MirageXR/Common/Scripts/ExperienceAPI](/Assets/MirageXR/Common/Scripts/ExperienceAPI) and consists of three parts: the ExperienceService, the ExperienceAPIService, and the RemoteUnityLRS.

The ExperienceAPIService is a wrapper for the TinCan RemoteUnityLRS, encapsulating its complexity to make sending xAPI statements as easy as possible (= one line of code).

It makes dropping a statement to an xAPI learning record store (aka 'end point') as easy as pie:

```
ServiceManager.GetService<ExperienceAPIService>().SendMessage(
	userName, 
	"http://adlnet.gov/expapi/verbs/launched", 
	"MirageXR"
);
```

The ExperienceService binds the ExperienceAPIService to the MirageXR applications, setting callbacks to the EventManager for all key system events (activity loaded, start activity, activate augmentation, start action step, finish action step, activity completed, possibly more in the future).

## xAPI Vocabulary Profile

|     Verb ID                                          |     Verb Name      |     Use in   Objects              |
|------------------------------------------------------|--------------------|-----------------------------------|
|     Primitives                                       |                    |                                   |
|     http://id.tincanapi.com/verb/viewed              |     viewed         |     label,   image, model         |
|     http://activitystrea.ms/schema/1.0/find          |     found          |     detect                        |
|     http://activitystrea.ms/schema/1.0/listen        |     listened_to    |     audio,   sound                |
|     http://activitystrea.ms/schema/1.0/watch         |     watched        |     video                         |
|     Action glyphs                                    |                    |                                   |
|     http://id.tincanapi.com/verb/focused             |     focused_on     |     act:Highlight,   act:Point    |
|     http://activitystrea.ms/schema/1.0/open          |     opened         |     act:OpenBox                   |
|     http://activitystrea.ms/schema/1.0/close         |     closed         |     act:CloseBox                  |
|     https://wekit-community.org/verb/packed          |     packed         |     act:Pack                      |
|     https://wekit-community.org/verb/unpacked        |     unpacked       |     act:Unpack                    |
|     https://wekit-community.org/verb/picked          |     picked         |     act:Pick                      |
|     https://wekit-community.org/verb/placed          |     placed         |     act:Place                     |
|     https://wekit-community.org/verb/screwed         |     screwed        |     act:Screw                     |
|     https://wekit-community.org/verb/unscrewed       |     unscrewed      |     act:Unscrew                   |
|     https://wekit-community.org/verb/rotated         |     rotated        |     act:Rotate                    |
|     https://wekit-community.org/verb/lowered         |     lowered        |     act:Lower                     |
|     https://wekit-community.org/verb/located         |     located        |     act:Locate                    |
|     https://wekit-community.org/verb/lubricated      |     lubricated     |     act:Lubricate                 |
|     https://wekit-community.org/verb/painted         |     painted        |     act:Paint                     |
|     https://wekit-community.org/verb/plugged         |     plugged        |     act:Plug                      |
|     https://wekit-community.org/verb/unplugged       |     unplugged      |     act:Unplug                    |
|     https://wekit-community.org/verb/unfastened      |     unfastened     |     act:Unfasten                  |
|     https://w3id.org/xapi/dod-isd/verbs/measured     |     measured       |     act:Measure                   |
|     Further predicates                               |                    |                                   |
|     https://wekit-community.org/verb/noticed         |     noticed        |     vfx   (vfx:*)                 |
|     https://wekit-community.org/verb/met             |     met            |     character   (char:*)          |
|     Basic activity interaction                       |                    |                                   |
|     http://adlnet.gov/expapi/verbs/launched          |     launched       |     activity   - started          |
|     http://adlnet.gov/expapi/verbs/initialized       |     initialized    |     activity   - loaded           |
|     http://activitystrea.ms/schema/1.0/complete      |     completed      |     activity   - completed        |
|     http://activitystrea.ms/schema/1.0/start         |     started        |     step   - activated            |
|     http://activitystrea.ms/schema/1.0/experience    |     experienced    |     step   - deactivated          |
