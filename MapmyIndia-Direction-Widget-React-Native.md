![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)


# MapmyIndia Direction Widget React Native

## Getting started

`npm install mapmyindia-direction-widget-react-native`

* Install peerDependencies 
~~~javascript
npm i mapmyindia-map-react-native-beta
~~~


* If using React-native<0.60

` react-native link mapmyindia-direction-widget-react-native`


### Installation


### Android

* Add followling line in `android/build.gradle` file:-

```diff
allprojects {
   repositories {
            mavenLocal()
            maven {
// All of React Native (JS, Obj-C sources, Android binaries) is installed from npm
           url("$rootDir/../node_modules/react-native/android")
            }
           maven {
 // Android JSC is installed from npm
    url("$rootDir/../node_modules/jsc-android/dist")
          }

  
+       maven { url 'https://maven.mapmyindia.com/repository/mapmyindia/'}

           google()
           jcenter()
           maven { url 'https://www.jitpack.io' }

         }

}
```

* Add followling line in `android/app/build.gradle` file:-


```diff
defaultConfig {

applicationId "com.example"

minSdkVersion rootProject.ext.minSdkVersion

targetSdkVersion rootProject.ext.targetSdkVersion

versionCode 1

versionName "1.0"

+ multiDexEnabled true

}
+ dataBinding {
+    enabled true
+   }
```

### ios

* run **pod install** from ios folder

## Usage

#### Step 1: Import 
```javascript
import  MapmyindiaDirectionWidget  from  "mapmyindia-direction-widget-react-native"
import  MapmyIndiaGL  from  'mapmyindia-map-react-native-beta';
```

#### Step 2.  Initialization
Initialize the SDK with your keys.
```javascript
// for map sdk
MapmyIndiaGL.setMapSDKKey(mapSDKKey);//place your mapsdkKey
MapmyIndiaGL.setRestAPIKey(restAPIKey);//your restApiKey
MapmyIndiaGL.setAtlasClientId(atlasClientId);//your atlasClientId key
MapmyIndiaGL.setAtlasClientSecret(atlasClientSecret); //your atlasClientSecret key
MapmyIndiaGL.setAtlasGrantType(atlasGrantType);

//restApi sdk
MapmyIndia.setRestApiKey(restAPIKey);//your restApiKey
MapmyIndia.setClientId(atlasClientId);//your atlasClientId key
MapmyIndia.setClientSecret(atlasClientSecret);//your atlasClientSecret key
```

#### Step 3:  Open MapmyindiaDirectionWidget  

```javascript
 try {
  const  data = await  MapmyindiaDirectionWidget.openDirectionWidget({});
  console.log(JSON.stringify(data));
  } catch (e) {
 //error log
  }
```
#### Request  Props
1.  resource(String)`:  **Below are the available resource:**
    -   DirectionsCriteria.RESOURCE_ROUTE  **(Default)**: to calculate a route & its duration without considering traffic conditions.
    -   DirectionsCriteria.RESOURCE_ROUTE_ETA get the updated duration of a route considering live traffic; Applicable for India only "region=ind" and "rtype=1" is not supported. This is different from route_traffic; since this doesn't search for a route considering traffic, it only applies delays to the default route.

    -   DirectionsCriteria.RESOURCE_ROUTE_TRAFFIC:  
    to search for routes considering live traffic.

2.  `showAlternative(Boolean)`: Show alternative routes.
3.  `profile(String)`:  **Below are the available profile:**
    -   DirectionsCriteria.PROFILE_DRIVING  **(Default)**:Meant for car routing
    -   DirectionsCriteria.PROFILE_WALKING: Meant for pedestrian routing. Routing with this profile is restricted to route_adv only. region & rtype request parameters are not supported in pedestrian routing
    -   DirectionsCriteria.PROFILE_BIKING:Meant for two-wheeler routing. Routing with this profile is restricted to route_adv only. region & rtype request parameters are not supported in two-wheeler routing.
    -   DirectionsCriteria.PROFILE_TRUCKING:Meant for Truck routing. Routing with this profile is restricted to route_adv only. region & rtype request parameters are not supported in truck routing.
4.  `overview(String)`: Add overview geometry either full, simplified according to highest zoom level it could be display on, or not at all.  **Below are the available value:**
    -   DirectionsCriteria.OVERVIEW_FULL
    -   DirectionsCriteria.OVERVIEW_FALSE
    -   DirectionsCriteria.OVERVIEW_SIMPLIFIED
5.  `steps(Boolean)`: Return route steps for each route leg. Possible values are true/false. By default it will be used as false.
6.  `excludes(List<String>)`  : Additive list of road classes to avoid, order does not matter.  **Below are the available value:**
    -   DirectionsCriteria.EXCLUDE_FERRY
    -   DirectionsCriteria.EXCLUDE_MOTORWAY
    -   DirectionsCriteria.EXCLUDE_TOLL
7.  `showStartNavigation(Boolean)`: To show the Start Navigation button if the origin is current location.
8.  `destination`: You can use  this  to pass the destination in direction widget:
	    -   `destination:{longitude:77.56,latitude:28.67,name:"MapmyIndia",address:"Okhla,New Delhi"}`: It takes coordinate, place name and place address
    -   `destination:{eloc:"MMI000",name:"MapmyIndia",address:"Okhla,New Delhi"}`: It takes eloc, place name and place address
9.  `source`: You can use  this  to pass the source in direction widget(Only for IOS):
     -   `source:{longitude:77.56,latitude:28.67,name:"MapmyIndia",address:"Okhla,New Delhi"}`: It takes coordinate, place name and place address
    -   `source:{eloc:"MMI000",name:"MapmyIndia",address:"Okhla,New Delhi"}`: It takes eloc, place name and place address 
10.  `searchPlaceOption(PlaceOptions`): To set the properties of search widget


####  PlaceOptions
1. `location(string)`: set location around which your search will appear. Ex. `"77.56,28.34"`
2. `filter(String)`: this parameter helps you restrict the result either by mentioning a bounded area or to certain eloc (6 digit code to any poi, locality, city, etc.), below mentioned are the both types:

	  -   `filter`  = bounds: lat1, lng1; lat2, lng2 (latitude, longitude) {e.g. filter("bounds: 28.598882, 77.212407;    28.467375, 77.353513")
	   -   `filter`  = cop: {eloc} (string) {e.g. filter("cop:YMCZ0J") 
   
3.  `historyCount(number)`: Maximum number of history results appear. **(Android )**
    
4.   `zoom(number)`: takes the zoom level of the current scope of the map (min: 4, max: 18).
    
5.  `saveHistory(Boolean)`: If it sets to  `true`  it shows the history selected data. **(Android )**
6.   `pod(String)`: 1. it takes in the place type code which helps in restricting the results to certain chosen type.**Below mentioned are the codes for the pod**
    
     -   PlaceOptionsConstants.POD_SUB_LOCALITY
     -   PlaceOptionsConstants.POD_LOCALITY
     -   PlaceOptionsConstants.POD_CITY
     -   PlaceOptionsConstants.POD_VILLAGE
     -   PlaceOptionsConstants.POD_SUB_DISTRICT
     -   PlaceOptionsConstants.POD_DISTRICT
     -   PlaceOptionsConstants.POD_STATE
     -   PlaceOptionsConstants.POD_SUB_SUB_LOCALITY
7.  `tokenizeAddress(Boolean)`: provides the different address attributes in a structured object.
    
8.   `backgroundColor(HexColor)`: to set the background color of the widget
    
9.   `toolbarColor(HexColor)`: to set the toolbar color of the widget.
    
10.   `hint(String)`: To set the hint on the Search view of the widget.**(Android)**
11. `attributionHorizontalAlignment(int)`: To set the vertical alignment for attribution.  **Below mentioned are the values:**
    
    -   PlaceOptionsConstants.GRAVITY_LEFT
    -   PlaceOptionsConstants.GRAVITY_CENTER
    -   PlaceOptionsConstants.GRAVITY_RIGHT
12.   `attributionVerticalAlignment(int)`: To set the horizontal alignment for attribution.  **Below mentioned are the values:**
    
    -   PlaceOptionsConstants.GRAVITY_TOP
    -   PlaceOptionsConstants.GRAVITY_BOTTOM'
13.    `logoSize(int)`: To set the logo size.  **Below mentioned are the values:**
    
    -   PlaceOptionsConstants.SIZE_SMALL
    -   PlaceOptionsConstants.SIZE_MEDIUM
    -   PlaceOptionsConstants.SIZE_LARGE

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite)

Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)

[Stack Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)

Ask a question under the mapmyindia-api

![](https://www.mapmyindia.com/api/img/icons/support.png)

