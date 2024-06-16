we used Glide Library to load images
## Permission and Dependency Setting
permission setting
```
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" /> 
<!-- 저장소 권한 -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

dependency setting
```
implementation 'com.github.bumptech.glide:glide:4.11.0'
```

## Load Images
load image to an ImageView
```
Glide.with(this@SearchProductDetailActivity)
    .load(image).into(activityProductDetailProductImgIv)
```