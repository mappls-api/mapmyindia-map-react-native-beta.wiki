![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)

# Mapmyindia Maps SDK for React Native beta

**Welcome to the mapmyindia-map-react-native-beta wiki!**

# Android Installation

## Files Setup

### project:android

- We need to add some files into `project:android` folder
- Cut these files from `/node_modules/mapmyindia-map-react-native-beta/android/` and paste into `project:android` Folder

* `libandroid-telemetry_v2.2.10`
* `MapboxGLAndroidSDK_v5.4.1`

## Gradle Setup

### project:build.gradle

We need to add some `repositories` in order to get our dependencies.

* `jcenter()`
* `https://jitpack.io`
* `http://maven.google.com`

```
allprojects {
    repositories {
        jcenter()
        maven { url "$rootDir/../node_modules/react-native/android" }
        maven { url "https://jitpack.io" }
        maven { url "https://maven.google.com" }
    }
}
```

### app:build.gradle

Add project under `dependencies`

```
dependencies {
    compile (project(':mapbox-react-native-mapbox-gl')) 
    // OR implementation (project(':mapbox-react-native-mapbox-gl'))
    {
	    compile ('com.squareup.okhttp3:okhttp:3.6.0')
	    // OR implementation ('com.squareup.okhttp3:okhttp:3.6.0')
		{
		      force = true
	    }
    }
}
```
Replace project under `buildTypes`
```
  buildTypes {
    release {
        minifyEnabled enableProguardInReleaseBuilds
        multiDexEnabled true
        proguardFiles getDefaultProguardFile("proguard-android.txt"), "proguard-rules.pro"
      }
      debug{
        multiDexEnabled true
      }
    }
  ```

Update Android SDK version if you did `react-native init`, we want to be on `26` or higher.
* `compileSdkVersion 26`
* `buildToolsVersion "26.0.1"`
* `targetSdkVersion 26`

### settings.gradle

Include project, so gradle knows where to find the project

```
include ':app'
include 'mapbox-react-native-mapbox-gl', ':MapboxGLAndroidSDK_v5.4.1', ':libandroid-telemetry_v2.2.10'
project(':mapbox-react-native-mapbox-gl').projectDir = new File(rootProject.projectDir, '../node_modules/mapmyindia-map-react-native-beta/android/rctmgl')
```

### MainApplication.java

We need to register our package

Add `import com.mapbox.rctmgl.RCTMGLPackage;` as an import statement and
`new RCTMGLPackage()` in `getPackages()`

Here is an example
```
package com.rngltest;

import android.app.Application;

import com.facebook.react.ReactApplication;
import com.facebook.react.ReactNativeHost;
import com.facebook.react.ReactPackage;
import com.facebook.react.shell.MainReactPackage;
import com.facebook.soloader.SoLoader;
import com.mapbox.rctmgl.RCTMGLPackage;


import java.util.Arrays;
import java.util.List;

public class MainApplication extends Application implements ReactApplication {

  private final ReactNativeHost mReactNativeHost = new ReactNativeHost(this) {
    @Override
    public boolean getUseDeveloperSupport() {
      return BuildConfig.DEBUG;
    }

    @Override
    protected List<ReactPackage> getPackages() {
      return Arrays.<ReactPackage>asList(
          new MainReactPackage(),
          new RCTMGLPackage()
      );
    }
  };

  @Override
  public ReactNativeHost getReactNativeHost() {
    return mReactNativeHost;
  }

  @Override
  public void onCreate() {
    super.onCreate();
    SoLoader.init(this, /* native exopackage */ false);
  }
}
```

#### Example
```js
  import Mapmyindia from 'mapmyindia-map-react-native-beta';

  Mapmyindia.setMapSDKKey('MapSDKKey');
  Mapmyindia.setRestAPIKey("RestAPIKey");
  Mapmyindia.setAtlasClientId("ClintId");
  Mapmyindia.setAtlasClientSecret("ClientSecret");
  Mapmyindia.setAtlasGrantType("GrantType");
  Mapmyindia.init();
```

```js
  <Mapmyindia.MapView
          style={{flex: 1}}
          ref={(map) => {this.mapRef = map}}
          zoomLevel={14}
          minZoomLevel={4}
          maxZoomLevel={22}
          centerCoordinate={[77.231409,28.6162]}
    >
    </Mapmyindia.MapView>
```

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite) 
Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)
[Stack Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)
Ask a question under the mapmyindia-api

![](https://www.mapmyindia.com/api/img/icons/support.png)
[Support](https://www.mapmyindia.com/api/index.php#f_cont)
Need support? contact us!

![](https://www.mapmyindia.com/api/img/icons/blog.png)
[Blog](http://www.mapmyindia.com/blog/)
Read about the latest updates & customer stories


> © Copyright 2019. CE Info Systems Pvt. Ltd. All Rights Reserved. | [Terms & Conditions](http://www.mapmyindia.com/api/terms-&-conditions)
> mapbox-gl-native copyright (c) 2014-2018 Mapbox.
>  Written with [StackEdit](https://stackedit.io/) by MapmyIndia.