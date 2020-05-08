# FAQ

### Unium does not work when do a build?

Unium is disabled by default for release. You need to ensure you have the `development build` flag set. Alternatively you can enable it in your build defines if you need to turn it on for release builds.

### How do I click a UI button?

You can invoke the OnClick() event. For example
```
/q/scene/Canvas/MyButton.Button.onClick.Invoke()
```
Or just
```
/q/scene/Canvas/MyButton.Button.onClick()
```

### How do I get texture data from an Image?

From the [Image component](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Image.html) you can obtain the texture and from that you can get the name, hash and raw pixel data.
```
/q/scene//AnObject.Image.mainTexture.name
/q/scene//AnObject.Image.mainTexture.imageContentsHash
/q/scene//AnObject.Image.mainTexture.GetRawTextureData()
```