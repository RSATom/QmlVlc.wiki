What I have done:

* Use this tutorial https://bitbucket.org/edwardcw/libvlc-android-sample for building libvlc for Android. It is very very important to use a special revision of the git repository. So do NOT forget to apply "git checkout b01969a4bfe1b2fa4580f5e8df08dc29566d7a16". Furthermore I only get it compiled with Android NDK Version 9 (http://dl.google.com/android/ndk/android-ndk-r9d-linux-x86_64.tar.bz2).

* On a terminal in the checked out git repository execute "export ANDROID_ABI=armeabi-v7a" and "export ANDROID_NDK=/path/to/your/android-ndk-r9d/"

* Run "./compile.sh release" 3 times until it says that it cannot download "ant" package

I did not know whether that is the correct way but it seems that "ant" is not necessary to download if you have it already installed on your system "apt-get install ant". However the script stops when it cannot download "ant". 
So we simply remove the check:

Open the file "vlc/extras/tools/bootstrap" with a editor and remove the line "check ant". Save the file.

* Run "./compile.sh release" the last time
* Run "make .sdk"

After that we have a compiled "libvlcjni.so" file in "vlc-sdk/libs/armeabi-v7a". This is our "libvlc" file which we can use to compile "QmlVlcDemo" on an Android Device.

In Qt Creator open "QmlVlcDemo.pro" and add or replace

`win32 {`

`LIBS += $$PWD/deps/libvlc-sdk/lib/msvc/libvlc.lib`

`} else {`

`LIBS +=/path/to/your/gitrepo/android/libvlc/libs/armeabi-v7a/libvlcjni.so`

`}`

In the last step copy the content from "vlc-sdk/libs/armeabi-v7a" to "/path/to/QT/Programs/Qt/Qt5.4.1/5.4/android_armv7/lib"

After that it shoud be possible to build and run the project "QmlVlcDemo".

Maybe you can add this steps to a Wiki or README Page, RSATom? I have double check the steps which I have descriped here. It should work!

The performance is very good! NO stutter, NO sync problems. I run "Live TV" from an Set Up Box over UPNP.

**NOTE:**

Performance is good until you are running SD content. For 1080p content the performance is very bad. Maybe there is a problem with old libvlc.