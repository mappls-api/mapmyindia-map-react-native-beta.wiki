![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)

# Mapmyindia Maps SDK for React Native beta

**Welcome to the mapmyindia-map-react-native-beta wiki!**

# iOS Installation

### Add Native Mapmyindia SDK Framework

* Select your project in the `Project navigator`. 
* Click `General` tab then add `node_modules/mapmyindia-map-react-native-beta-dev/ios/Mapbox.framework` to `Embedded Binaries`. 

:collision: **Important, make sure you're adding it to general -> `Embedded Binaries` :collision:**

* Click 'Add other' to open the file browser and select Mapbox.framework.
* Select the 'Copy items if needed' checkbox.

![](https://github.com/MapmyIndia/mapmyindia-map-react-native-beta/blob/master/assets/emb.png)

### Add React Native Mapmyindia SDK Files
* In the Xcode's `Project navigator`, right click on the `Libraries` folder ➜ `Add Files to <...>`. 
* Add `node_modules/mapmyindia-map-react-native-beta/ios/RCTMGL.xcodeproj`.
* Then in Xcode navigate to `Build Phases` click on it and you should see `Link Binary with Libraries`, we need to add `libRCTMGL.a`.type libRCTMGL in searchbar then add it.

### Add Framework Header Search Paths
* In the `Build Settings` of your application target search for `FRAMEWORK_SEARCH_PATHS`. 
* Add `$(PROJECT_DIR)/../node_modules/mapmyindia-map-react-native-beta/ios` non-recursive to your `Framework Search Paths`.

**Important** If their is a select input under `Debug` line, choose `Any iOS SDK`.

### Add Run Script

* In the `Build Phases` tab, click the plus sign and then `New Run Script Phase`.

![](https://github.com/MapmyIndia/mapmyindia-map-react-native-beta/blob/master/assets/run_script.png)

* Open the newly added `Run Script` and paste:

```bash
 "${BUILT_PRODUCTS_DIR}/${FRAMEWORKS_FOLDER_PATH}/Mapbox.framework/strip-frameworks.sh"
```

#### Example
```js
  import Mapmyindia from 'mapmyindia-map-react-native-beta';

  Mapmyindia.setMapSDKKey('MapSDKKey');
  Mapmyindia.setRestAPIKey("RestAPIKey");
  Mapmyindia.setAtlasClientId("ClintId");
  Mapmyindia.setAtlasClientSecret("ClientSecret");
  Mapmyindia.setAtlasGrantType("GrantType");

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