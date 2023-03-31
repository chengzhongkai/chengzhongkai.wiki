## get apk from android
- get the list of installed packages  
`adb shell pm list packages`

- get the actual file name and location of the APK  
`adb shell pm path your-package-name`

- pull apk use adb  
`adb pull full/directory/of/the.apk`