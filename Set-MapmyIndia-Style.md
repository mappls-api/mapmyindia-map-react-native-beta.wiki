# [](https://github.com/MapmyIndia/mapmyindia-map-react-native-beta/wiki/Set-MapmyIndia-Style#set-mapmyindiamaps-style)[Set MapmyIndiaMaps style](https://github.com/MapmyIndia/mapmyindia-map-react-native-beta/wiki/Set-MapmyIndia-Style#Set-MapmyIndiaMaps-style)


MapmyIndia offers a range of preset styles to rendering the map. The user has to retrieve a list of styles for a specific account. The listing api would help in rendering specific style as well as facilitate the switching of style themes.

From the below reference code it would become quite clear that user has to specify style names and not URLs to use them. A default style is set for all account users to start with. To know more about available styles, kindly contact  [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

**This feature is available from version v0.2.0**

## List of Available Styles

To get the list of available styles:
```diff
<MapmyIndiaGL.MapView
+ didLoadedMapmyIndiaMapsStyles={data  => list of styles }
style={{flex:  1}}>
<MapmyIndiaGL.Camera
zoomLevel={4}
animationMode="moveTo"
centerCoordinate={DEFAULT_CENTER_COORDINATE}
/>
</MapmyIndiaGL.MapView>
```


`MapmyIndiaStyle`  contains below parameters:

1.  `description(String)`: Description of the style
2.  `displayName(string)`: Generic Name of style mostly used in MapmyIndia content.
3.  `imageUrl(String)`: Preview Image of style
4.  `name(String)`: Name of style used to change the style.

## Set MapmyIndia Style
To set MapmyIndiaMaps style reference code is below:

```diff
<MapmyIndiaGL.MapView
+ mapmyIndiaStyle={'styleName'}
style={{flex:  1}}>
<MapmyIndiaGL.Camera
zoomLevel={4}
animationMode="moveTo"
centerCoordinate={DEFAULT_CENTER_COORDINATE}
/>
</MapmyIndiaGL.MapView>
```

## To enable/disable last selected style
To enable/disable loading of last selected style:

```javascript
MapmyIndiaGL.setShowLastSelectedStyle(true);
```


For any queries and support, please contact:

![Email](https://camo.githubusercontent.com/b2cd762a044ca10c7b04baebc8898c53f1bc9eb26757cfeb2e2553ae28f2c97e/68747470733a2f2f7777772e676f6f676c652e636f6d2f612f6370616e656c2f6d61706d79696e6469612e636f2e696e2f696d616765732f6c6f676f2e6769663f736572766963653d676f6f676c655f677375697465)