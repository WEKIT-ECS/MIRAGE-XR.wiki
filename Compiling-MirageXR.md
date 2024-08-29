Developers have to configure a few things before being able to compile. Additionally, there are optional (!) Corporate Design settings that are good to know about. The system utilises several APIs which require API secrets to be configured -- like IBM Watson and SketchFab. If these are not configured, some or all functionality will not work properly. For example, if IBM Watson credentials are not provided, Character Augmentations cannot use AI mode.

- [API keys](#api-keys)
- [(Optional) Configure Corporate Design and Identity with the BrandManager](#configure-corporate-design-and-identity-with-the-brandmanager)
- [Assets Mapping Table](#assets-mapping-table)
- [Build](#build)

> [!Caution]
> Don't forget to set the desired build target (at the moment preferably Android!)

# API keys

> [!CAUTION]
> For all APIs to work when compiling, you will require the keys to be set up accordingly. If you have been invited to contribute, you should have received these keys as a set of files, or should have been granted access to the files. 

The API keys need to be set up as follows:

* SketchFab: The API id and secret need to be stored. To see how to generate these, see [API documentation](https://sketchfab.com/developers). You have to copy over three files you can obtain from the project team into this folder (which is in .gitignore and will not be syndicated!): `/Assets/MirageXR/Common/Resources/Credentials`. The three files are: ```SketchfabClient.asset```, ```SketchfabClient.json```, and ```SketchfabClientWithPassword.asset```. Subsequently, the ```sketchfab data object``` and the ```sketchfab login with password data``` object need to be assigned: ![sketchfab-setup](https://user-images.githubusercontent.com/183296/172896678-f5b5ea91-83c7-40a1-9352-96dd0d68723e.png)

* IBM Watson: you need to put a non-tracked `ibm-credentials.env` file into the `root` folder to be able to build the natural language processing capabilities for the character models. You will need to add the API secret key credentials for the following IBM Watson services: Tone Analyzer, Assistant, Speech-to-text, Text-to-speech, and the language translator (optional) services. The file is listed below, just replace the %KEY% values with the according API secrets for each service provided by the IBM Watson dashboard.  As with release 2.6 (develop branch from Feb 15 2024 onwards), we have phased out the assistant service and replaced it by openAI chatGPT support.

```bash
TONE_ANALYZER_APIKEY=%KEY%
TONE_ANALYZER_IAM_APIKEY=%KEY%
TONE_ANALYZER_URL=https://api.eu-gb.tone-analyzer.watson.cloud.ibm.com/instances/5f989edc-233e-42a0-98c5-9e1cefcf36c5
TONE_ANALYZER_AUTH_TYPE=iam
ASSISTANT_APIKEY=%KEY%
ASSISTANT_IAM_APIKEY=%KEY%
ASSISTANT_URL=https://api.eu-gb.assistant.watson.cloud.ibm.com/instances/7ca75d0a-966f-4350-91b8-06fb0e882de5
ASSISTANT_AUTH_TYPE=iam
SPEECH_TO_TEXT_APIKEY=%KEY%
SPEECH_TO_TEXT_IAM_APIKEY=%KEY%
SPEECH_TO_TEXT_URL=https://api.eu-gb.speech-to-text.watson.cloud.ibm.com/instances/00f5f658-9d9d-4b76-9505-d07885513919
SPEECH_TO_TEXT_AUTH_TYPE=iam
TEXT_TO_SPEECH_APIKEY=%KEY%
TEXT_TO_SPEECH_IAM_APIKEY=%KEY%
TEXT_TO_SPEECH_URL=https://api.eu-gb.text-to-speech.watson.cloud.ibm.com/instances/a597ad6c-b7a1-479f-a592-4fde6d504b2a
TEXT_TO_SPEECH_AUTH_TYPE=iam
LANGUAGE_TRANSLATOR_APIKEY=%KEY%
LANGUAGE_TRANSLATOR_IAM_APIKEY=%KEY%
LANGUAGE_TRANSLATOR_URL=https://api.eu-gb.language-translator.watson.cloud.ibm.com/instances/a1d20d77-8dae-49db-9aa3-5604e9d07753
LANGUAGE_TRANSLATOR_AUTH_TYPE=iam
```

* OpenAI: place file `openai.txt` into the folder `Assets/Resources/` folder which contains the following

```
OPENAI_KEY=
OPENAI_API_KEY=
OPENAI_ORGANIZATION=
```

* AI_server: place file `AI_Server.txt` into the folder `Assets/Resources/` which contains the following:

```
AI_API_URL=http://127.0.0.1:8000
AI_USERNAME=username
AI_PASSWORD=password
```

* Sentry: place the `SentryOptions.asset` into the folder `Assets/Resources/Sentry/` so that the settings are loaded correctly. If you are creating the Sentry configuration by hand, make sure you set a valid DSN and turn off debug logging, so that no in-editor error messages get tracked through to Sentry. Once the file has been added, you can check that its settings were correctly read by opening `Tools>Sentry` - if this shows a DSN, then Sentry is correctly configured:

![sentry-dsn](https://github.com/WEKIT-ECS/MIRAGE-XR/assets/183296/04c866f6-8f52-4bdc-8ccc-871963a791f5)

* Sentry client token: Place the file `SentryCliOptions.asset` into the folder `Assets/Plugins/Sentry/`. It seems that you could potentially do a lot with the auth token, depending on the allowed scopes that were checked when generating it, e.g., changing settings in the workspace or reading the error logs (see also https://github.com/expo/sentry-expo/issues/321#issuecomment-1464335081). We therefore have excluded this file as well via the .gitignore and you will have to place it as `Assets/Plugins/Sentry/SentryCliOptions.asset` manually. Once the file has been added, you can validate that its settings were correctly read by opening `Tools>Sentry` and checking if it shows an Auth token: 

![sentry-authtoken](https://github.com/WEKIT-ECS/MIRAGE-XR/assets/183296/bfffd45a-42ec-4a20-96b0-8b357cb5e41e)

# Configure corporate design and identity with the BrandManager

MirageXR supports white labelling: The user interface and app presentation can be skinned via config files and mapping tables. This is implemented via the [`BrandManager` class](https://github.com/WEKIT-ECS/lib-lee/blob/master/Runtime/ConfigManagement/BrandManager.cs) in [lib-lee](https://github.com/WEKIT-ECS/lib-lee/). 

> [!CAUTION]
> The default configuration for Hololens and for mobile is different for the list of ContentTypes (Hololens includes type 'Drawing'). To reset to default configuration, delete the config.json file, and it will be filed out automatically when run.

The `lib-lee` class `Settings` provides an editor window under the Unity menu `MirageXR/Settings/`, which helps setting the key corporate design elements into a configuration file residing in [`Assets/MirageXR/Config/Resources/MirageXRconfig.json`](https://github.com/WEKIT-ECS/MIRAGE-XR/blob/develop/Assets/MirageXR/Resources/MirageXRConfig.json). This is what the resulting file should look like:

```json
{
    "Version": "$appVersion",
    "CompanyName": "WEKIT ECS",
    "ApplicationName": "MirageXR",
    "MoodleURL": "https://learn.wekit-ecs.com",
    "XApiURL": "https://lrs.wekit-ecs.com/data/xAPI",
    "SplashScreenPath": "Assets/MirageXR/Logo/wekit-logo-v7.png",
    "LogoPath": "Assets/MirageXR/Logo/wekit-logo-v7.png",
    "SplashBackgroundColor": "000000",
    "PrimaryColor": "2EC4B6",
    "SecondaryColor": "FF9F1C",
    "TextColor": "FFFFFF",
    "TaskStationColor": "FF9F1C",
    "IconColor": "FFFFFF",
    "PathColor": "FFFFFF",
    "CalibrationMarkerPath": "Assets/MirageXR/Config/Resources/CalibrationImage/MirageXR_calibration_image_scaled.jpg",
    "PdfCalibrationMarkerPath": "Assets/MirageXR/Config/Resources/CalibrationImage/MirageXR_calibration_image_pdf",
    "TermsOfUsePath": "Assets/MirageXR/Config/Resources/TermsOfUseDefault.txt",
    "ContentTypes": [
        "image",
        "audio",
        "video",
        "ghosttracks",
        "label",
        "act",
        "effect",
        "model",
        "char",
        "pickandplace",
        "plugin",
        "imagemarker",
        "virtualinstructor"
    ]
}
```

## Configurable elements:

This includes: 
* App name
* Version number
* Splash Screen image
* Logo image
* Primary colours
* Repository server (MoodleURL)
* Learning Analytics server (xAPI LRS)
* Calibration marker file as image (for screen)
* Calibration marker file as PDF (for print)
* List of Content Augmentations to offer in the editor (this allows restricting editing to specific types only)

## Default servers

The servers are set via the BrandManager (see above). This includes:

* xAPI: The learning record store URL (LRS URL) is set in MirageXRServiceBootstrapper.cs
* LMS: The URL to Moodle is set

## End User License Agreement

Terms of Use: The end user license agreement is stored in [Assets/MirageXR/Config/Resources/TermsOfUseDefault.txt](https://github.com/WEKIT-ECS/MIRAGE-XR/blob/master/Assets/MirageXR/Config/Resources/TermsOfUseDefault.txt) and is filed in by the `BrandParser` class.

# Assets Mapping Table

Moreover, there are asset mapping tables to be set up which allow reducing resource load in the application. To set up this required mapping table for prefab assets (using the addressable methods), Unity will automatically prompt developers to configure ("build") a mapping table for where to load asset prefabs from.

# Build

Once all is configured, you switch the build target to either iOS, Android, or Universal Windows (target: Hololens) and build.

> [!Caution]
> Don't forget to set the desired build target (at the moment preferably Android!)
