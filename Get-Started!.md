***

<p align=center> :yellow_heart::blue_heart::green_heart:


# Development System
OS: Window 8 and Window 10  
IDE: Android Studio  
API 25: Android 7.0 (Nougat)  
Device: Samsung Galaxy Note 4, LG G6  
  
<br><br>  
### :cyclone: bleBeaconScanner in the SmartCampus app :iphone:

# How to Use
1. Create your Android project (or Prepare your application)
1. [Download](https://github.com/Gachon-SLB/bleBeaconScanner-1/blob/master/bleBeaconScanner-release.aar) our library 'bleBeaconScanner-release.aar' file
1. Copy the file that you downloaded and paste 'Libs' directory of your project
1. Add below code in your build.gradle file

<pre><code>
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile 'junit:junit:4.12'
    compile 'com.android.support:appcompat-v7:23.1.1'

    compile(name:bleBeaconScanner-release', ext:'aar')
}

repositories {
    flatDir {
        dirs 'libs'
    }
}
</code></pre>

[Reference: [안드로이드 스튜디오] 프로젝트에 AAR 파일 추가 방법](http://blog.naver.com/PostView.nhn?blogId=netrance&logNo=220687122619)

<br>
<p align=center> :point_right: If you need some more information in detail, you can check <a href="https://github.com/Gachon-SLB/bleBeaconScanner-1/wiki">here</a>! :point_left:   <br>
<p align=center> We hope it helps you! :pray:
<br><br>