# Ubuntu Android Studio Kurulumu
Buradaki linkten <a href="https://developer.android.com/studio/index.html"> Android Studio </a> indirin: 
<a href="https://developer.android.com/studio/index.html"> https://developer.android.com/studio/index.html </a>

***

## 1. Android Studio Kurulumu
```ubuntu
~/Downloads$ cd android-studio ls

~/Downloads/android-studio$ cd bin

~/Downloads/android-studio/bin$ ls
```
Ubuntu terminalden yukarıdaki kodları kullnarak Downloads dosyasındaki indirilen android-studio dosyasının içine giriyoruz.

```ubuntu

appletviewer.policy  idea.properties   lldb                studio.sh

fsnotifier           inspect.sh        log.xml             studio.vmoptions

fsnotifier64         libbreakgen64.so  studio64.vmoptions

fsnotifier-arm       libbreakgen.so    studio.png

```

Listelenen bu dosyalardaki **studio.sh** dosyasını çalıştırıyoruz

```ubuntu
~/Downloads/android-studio/bin$ sudo chmod 777 -R studio.sh
```
Gerekli chmod veriyoruz.

```ubuntu
[sudo] password for USERNAME:
```
 sonra şifremizi girip Android Studio'yu kuruyoruz.

***


## SDK Kurma

```ubuntu
~/Downloads/android-studio/bin$ sudo apt-get install lib32z1 lib32ncurses5 lib32bz2-1.0 lib32stdc++6
```
Yukarıdaki kodu yazıyoruz.

```ubuntu
[sudo] password for USERNAME:
```
 sonra şifremizi girip SDK'yı kuruyoruz.