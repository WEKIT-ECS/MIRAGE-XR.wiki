As developer, you will have to configure a few things before you are able to compile, and there are some additional optional settings that are good to know about.

## Mapping Table for Prefab Assets (Addressable)

Unity will automatically prompt you to configure ("build") the mapping table. 

## API keys



## Theme

Logo, Splashscreen, colours: The BrandConfiguration class (Assets/MirageXR/Editor/BrandConfiguration.cs) allows configuring all key UI elements centrally. The values are stored in Assets/MirageXR/Resources/MirageXRConfig.txt and will be filed in upon start of the app.

### Default servers

xAPI: The learning record store URL (LRS URL) is set in MirageXRServiceBootstrapper.cs

LMS: The URL to Moodle is set in...

### End User License Agreement

Terms of Use: The end user license agreement is stored in Assets/MirageXR/Resources/TermsOfUseDefault.txt and is filed in by the BrandConfiguration class.

