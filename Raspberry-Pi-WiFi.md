# Setting up WiFi on your Raspberry Pi
WiFi is configured in the file `wpa-supplicant`

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

It should look something like this:

    network={
        ssid="testing"
        psk="testingPassword"
    }