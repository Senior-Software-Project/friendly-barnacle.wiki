Back to [Contents Table](https://github.com/Senior-Software-Project/friendly-barnacle/wiki)

## Initial Setup
1. Download and install npm and node.js from the official (i) repository  or (ii) website:
   1. [node.js download with package managers](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
   1. [node.js download page](https://nodejs.org/en/download/)   
1. Install Expo:
   * `npm install -g expo-cli`   
1. Change directory to the project.
1. Install project environment:
   * `npm install`  
   * `npm install --peer-legacy-deps` 
1. Verify installation by:
   * `npm run testFinal` 
   * <del><code>expo start -w</code></del>
   * `expo run:android`   
      * <details><summary>Errors & Fixes:</summary>   

         * `adb not found`  
            1. Install Android Studio   
            1. Download Android SDK Platform-Tools from:   
               * Android Studio -> SDK Manager -> Appearance & Behavior -> System Settings -> Android SDK -> SDK Tools   
            1. Download an emulator from:   
               * Android Studio -> Device Manager -> Create Device   
            1. Add the Android SDK path to your system path if required, such as on Linux   
               * `adb --version` should output version from a system or IDE terminal.   
            1. Launch an emulator from the Device Manager and wait for the Android OS to boot to a home screen.   

         * `ERROR: JAVA_HOME is set to an invalid directory:`   
            * Set `JAVA_HOME` to the path of your JDK installation.   
         * `spawn /path/to/project/android/gradlew EACCES`
            * Is `JAVA_HOME` set to jdk-11?
            * Set gradlew file access to -rwxr-xr-x: `chmod 755 android/gradlew` 
         * `SDK location not found.`   
            * Set `ANDROID_SDK_ROOT` to the path of your Android SDK, found at:   
               * Android Studio -> SDK Manager -> Appearance & Behavior -> System Settings -> Android SDK -> Android SDK Location:
   
         * `Failed to construct transformer:  Error: error:0308010C:digital envelope routines::unsupported`   
            * On Linux & MacOS: `export NODE_OPTIONS=--openssl-legacy-provider` 
            * On Windows: `set NODE_OPTIONS=--openssl-legacy-provider`
      </details>

1. Configure eslint:
   * `npm init @eslint/config`

## Addition Documentation
* [Expo CLI](https://docs.expo.dev/workflow/expo-cli/)
* [React](https://reactjs.org/docs/hello-world.html])
* [Contribution Guide](https://github.com/Senior-Software-Project/friendly-barnacle/wiki/Contribution-Guide)