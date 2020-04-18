# Setup steps

1. Open terminal in your macbook, type ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
2. Type brew cask install android-platform-tools



# Important ADB commands
 
1. adb devices
2. adb install "your build path"
3. adb uninstall "your build path"
4. adb logcat or adb logcat -d > logs.txt  
5. adb shell am start -a android.intent.action.VIEW -d "your build URL"
6. adb shell monkey -p your.package.name -v 500