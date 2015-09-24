# Downloading WebCapsule
* Download the `ChromeShell` APK for _in-memory mode_ from [here](http://webcapsule.nis.cs.uga.edu/wp-content/uploads/2015/09/ChromeShell_in-memory.apk), and for _offloading mode_ from [here](http://webcapsule.nis.cs.uga.edu/wp-content/uploads/2015/09/ChromeShell_offloading.apk).
* Use the same `devtools_client.py` as for the Linux version of WebCapsule

# Running WebCapsule on Android
* Connect a bluetooth keyboard to the device.
* Install the [Null Input Method app](https://play.google.com/store/apps/details?id=com.apedroid.hwkeyboardhelperfree&hl=en) from Google Play.
* Switch the default input method on the device to Null Input Method, so to disable the virtual keyboard completely.
* Connect your Android device to your PC
* Checkout the Chromium code by following [these instructions](https://github.com/perdisci/WebCapsule/wiki/Compiling-WebCapsule).
* Install ChromeShell to the device: 

  `./build/android/adb_install_apk.py --apk ChromeShell.apk`
* Start chrome_shell on the device:

  `. build/android/envsetup.sh`

  `./build/android/adb_run_chrome_shell`
* Setup port forwarding to `chrome_shell`'s `devtools`.

  `adb forward tcp:54321 localabstract:chrome_shell_devtools_remote`
* Start WebCapsule's `devtools_client` and following the same steps listed in [Running WebCapsule](https://github.com/perdisci/WebCapsule/wiki/Download-and-Run) 