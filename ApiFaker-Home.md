We are using [racoon](https://github.com/onyxbits/raccoon4) to download apk files, this requires the creation of a google account "apkfakedownloader@gmail.com" in our case.

First we are going to try to modify [contacts](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/master/core/java/android/provider/ContactsContract.java
) rights to return empty list.
