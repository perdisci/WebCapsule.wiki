
# Download and Setup WebCapsule's Binaries

* The binaries for in-memory recrod&replay mode can be downloaded from here
* The binaries for offloading recrod&replay mode can be downloaded from here
* Download WebCapsule's `devtools_client`

# Running WebCapsule 

These instructions have been tested on Ubuntu version XXX

* Start Chromium as follows:

  `./chrome --safebrowsing-disable-auto-update --remote-debugging-port=54321 "URL-TO-VISIT"`

* Start WebCapsule's `devtools_client` and connect to Chrome

  `python devtools_client.py http://localhost:54321/json`
        
* On the `devtools_client` console, type the following commands to get started:
            
  * For in-memory record&replay mode:
                    
    1. Load a website (e.g., wikipedia.org)
    2. Choose the tab you want to record (e.g., type `0`)
    3. Start recording by typing `StartRecording`
    4. Do some browsing (e.g., navigate through different pages on wikipedia.org)
    5. When you are ready to stop recording, type `StopRecording`
    6. To start replaying the trace that you just recorded, type `StartReplay`

  * For the offloading record&replay mode:
    1. Follow steps `a-e` as for the in-memory mode.
    2. Type `DumpRecording FILENAME`, where `FILENAME` is the name of your browsing trace file

                Close the browser after stoprecording
                In the terminal, run the following command:
                python offloading_assembler.py offloaded-data-.txt > website.dump
                Start the browser and devtool again by:
                ./chrome --safebrowsing-disable-auto-update --remote-debugging-port=54321 "about:blank"
                python devtools_client.py http://localhost:54321/json
                In the devtool, choose tab 0 by typing
                0
                Load the offloaded recording trace by:
                LoadRecording website.dump
                start replaying the trace by typing in:
                StartReplay
    Running WebCapsule on Android
        Download the binary for in memory mode here and for offloading mode here.
        Use the same devtool package
        Connect a bluetooth keyboard to the device.
        Install “Null Input Method” app (https://play.google.com/store/apps/details?id=com.apedroid.hwkeyboardhelperfree&hl=en) from Google Play.
        Switch the default input method to Null Input Method to disable the virtual keyboard completely.
        Connect your Android device to your PC
        Install Chrome Shell to the device.
        ./build/android/adb_install_apk.py --apk ChromeShell.apk
        Start chrome_shell on the device
        . build/android/envsetup.sh
        ./build/android/adb_run_chrome_shell
        Setup port forwarding to chrome_shell devtools.
        adb forward tcp:54321 localabstract:chrome_shell_devtools_remote
        Start the devtool and following the steps from step 5 under “Running WebCapsule on Ubuntu”
