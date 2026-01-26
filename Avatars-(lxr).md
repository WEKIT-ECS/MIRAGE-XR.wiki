Avatars come from an lxr endpoint:

* `http://repository.wekit-ecs.com:8001/avatar/list` 
* `http://repository.wekit-ecs.com:8001/avatar/get?avatar_name=Fridolin` 
* `http://repository.wekit-ecs.com:8001/avatar/thumbnail/get?avatar_name=Fridolin`
* `http://repository.wekit-ecs.com:8001/avatar/thumbnail/post?avatar_name=Fridolin` + thumbnail=binary + glb=binary

The avatars are deposited into a bucket on MinIO with name `avatars`, each with a folder with avatar_name that contains `avatar.glb` and `thumbnail.png`. This is what `list` returns:

```
{
    "detail": null,
    "data": [
        "MaleSheik",
        "Mikhail",
        "DefaultAvatar",
        "FemaleBlondBusinessAttire",
        "Benedikt",
        "FemaleDarkHairBlackClothing",
        "FemaleBlondeMirageXRShirt",
        "FemaleDarkHairJumper",
        "Mikhail2",
        "DocumentationAvatar2",
        "FemalePonytailBlackClothing",
        "PurpleHair",
        "FemaleRedhair",
        "MaleLongerBrownHair",
        "Fridolin2",
        "FemaleDarkBob",
        "MaleGreyHairGlasses",
        "Fridolin",
        "Maurice",
        "Carlo",
        "FemaleBlondBlackClothing",
        "DocumentationAvatar"
    ]
}
```