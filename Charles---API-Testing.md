# Setup steps 

NOTE : Make sure your device and macbook should be on same Wifi 

1. Open URL https://www.charlesproxy.com/download/ & install latest version on your macbook.
2. Open settings > Wifi & Internet > Wifi > click on setting icon of the connected wifi > edit > advanced options > select proxy "Manual" > Type the local IP which is appearing under help > Local IP address from your charles running on your macbook and poxy-port "8888"
3. Type "Charles SSL certificate download" on your mobile browser & open URL https://www.charlesproxy.com/getssl/
& install the certificate with certificate name.
4. Install the debug .APK in your mobile & open it and observe that API's are appearing in charles on your macbook. 

# How to use 

1. Open Charles on your macbook and simply open the drop down under "other hosts".
2. Select the API and right click > click on "Enable SSL proxying".
3. Again select the same API and right click > click on "Focus".
4. Now the selected API is appearing on top, even if you close or clear the session it will appear next time on top whenever you hit the same API while using the .APK

# BreakPoint