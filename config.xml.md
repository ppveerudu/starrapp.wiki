<?xml version="1.0" encoding="UTF-8"?>
<widget xmlns 		= "http://www.w3.org/ns/widgets"
        xmlns:gap 	= "http://phonegap.com/ns/1.0"
		 xmlns:android = "http://schemas.android.com/apk/res/android"
        id        	= "com.starleap.app"
        version   	= "1.0.0">

	
		
	<name>Starleap</name>
 <description>
            Starleap
        </description>
	
  
<preference name="phonegap-version" value="3.6.3"/>
	<preference name="webviewbounce" value="false" />
<preference name="android-minSdkVersion" value="14" />
<!--Sdk version 11-->
 
<preference name="exit-on-suspend" value="false" />

<gap:config-file platform="android" parent="/manifest/application"> <activity android:launchMode="singleTask" /> </gap:config-file>
 

	
<preference name="ios-statusbarstyle" value="black-opaque" />
<preference name="orientation" value="portrait"/>
<preference name="webviewbounce" value="false" />

 
	<preference name="prerendered-icon" value="true" />
 

	<icon src="icons/android/mdpi.png" gap:platform="android" gap:density="mdpi" />
	<icon src="icons/android/hdpi.png" gap:platform="android" gap:density="hdpi" />
	<icon src="icons/android/xhdpi.png" gap:platform="android" gap:density="xhdpi" />
	<icon src="icons/android/xxhdpi.png" gap:platform="android" gap:density="xxhdpi" />

	 

	
 
 
	<gap:splash src="splash/android/ldpi.png" gap:platform="android" gap:density="ldpi" />
	<gap:splash src="splash/android/mdpi.png" gap:platform="android" gap:density="mdpi" />
	<gap:splash src="splash/android/hdpi.png" gap:platform="android" gap:density="hdpi" />
	<gap:splash src="splash/android/xhdpi.png" gap:platform="android" gap:density="xhdpi"/> <!--width="1020px" height="960px" /> -->
<!-- <gap:splash src="splash.png" /> <gap:plugin name="org.apache.cordova.geolocation" version="0.3.10" />	 -->
	<feature name="http://api.phonegap.com/1.0/contacts"/>
	<feature name="http://api.phonegap.com/1.0/network"/>
	<feature name="http://api.phonegap.com/1.0/device"/>
	 
	 
<gap:plugin name="nl.x-services.plugins.socialsharing" />
<gap:plugin name="com.vladstirbu.cordova.instagram" spec="0.4.1" source="pgb" />
	<!--<plugin name="my.org.apache.cordova.file" spec="1.3.0" source="pgb" />
	<plugin name="com.vladstirbu.cordova.instagram" spec="0.4.1" source="pgb" />
	<gap:plugin name="it.zerob.cordova.screenshot"   />
	-->
	<gap:plugin name="com.darktalker.cordova.screenshot"  />
	<gap:plugin name="org.apache.cordova.media-capture"  />
	
<gap:plugin name="org.apache.cordova.globalization" version="0.3.1" />
<gap:plugin name="org.apache.cordova.geolocation" />
 
<gap:plugin name="org.apache.cordova.splashscreen"  />
<preference name="SplashScreen" value="foo" />
<preference name="SplashScreenDelay" value="10000" />
<gap:plugin name="org.apache.cordova.network-information" version="0.2.12" />
 
<gap:plugin name="org.apache.cordova.device" version="0.2.12" />
 <gap:plugin name="org.apache.cordova.dialogs"/>
	<preference name="webviewbounce" value="false" />
<gap:plugin name="com.phonegap.plugins.pushplugin"/>
 <gap:plugin name="org.apache.cordova.contacts" version="0.2.13" />

<access origin="*" subdomains="true" />

</widget>
