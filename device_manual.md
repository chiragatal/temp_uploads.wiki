# Espressif ZeroCode

Your device is now flashed and you are ready to go.

This firmware has test certificates, which cannot be used for production device. When you place an order, the ZeroCode modules will have the production certificates.

## Setup code

Scan the below QR Code from any of the Matter supported phone apps to setup the device. You can also use the manual setup code.

<img src="https://esp-ezc-launchpad-259985259210-stage.s3.us-east-1.amazonaws.com/companies/64QOBOXTATABVUYRJ4A4CK/products/VATD3ZWGTUW5Z22G4GROMC/863550740_1688737963/qrcode.png" alt="qrcode" width="50%" />

## Device setup

Here's how you can get started with using this device with any of your favourite Ecosystems:

<details>
<summary>Amazon</summary>

* Requirements:
    * Latest Amazon Alexa app on an Android Device.
    * One of these devices already setup in your network:
        * Amazon Echo Dot 3rd gen or higher
        * Amazon Echo 4th gen or higher
        * Amazon Echo Show
* Setup:
    * In the Alexa app, go to devices.
    * Click the `+` icon on the top right, and select `Add Device`.
    * Then scroll to the bottom and select `Other`. Then select `Matter`.
    * Scan the QR code or enter the setup code manually.
    * The device setup should start.
    * You will be prompted to enter your network credentials.
    * In about a minute, the app should show that the device has been added successfully.
* Control:
    * You should be able to control the device using the Alexa app.
    * You can also use `Alexa` and use voice to control your device.

</details>

<details>
<summary>Apple</summary>

* Requirements:
    * Latest Apple Home app on an Apple Device.
    * One of these devices already setup in your network:
        * Apple Homepod
        * Apple TV
* Setup:
    * In the Apple Home app, go to devices.
    * Click the `+` icon on the top right, and select `Add Accessory`.
    * Scan the QR code or enter the setup code manually.
    * The device setup should start.
    * In about a minute, the app should show that the device has been added successfully.
* Control:
    * You should be able to control the device using the Apple Home app.
    * You can also use `Siri` and use voice to control your device.

</details>

<details>
<summary>Google</summary>

* Requirements:
    * Latest Google Home app on an Android Device.
    * One of these devices already setup in your network:
        * Google Home mini 2nd gen or higher
        * Google Home
        * Google Home Max
        * Nest Hub
        * Nest Hub Max
    * Since the device has test certificates, your Google account needs to be registered to be able to setup the device. You can share your Google email ID with us, and we can enable your account.
* Setup:
    * In the Google Home app, go to devices.
    * Click the `+ Add` Button, and select `New device`.
    * Scan the QR code or enter the setup code manually.
    * The device setup should start.
    * In about a minute, the app should show that the device has been added successfully.
* Control:
    * You should be able to control the device using the Google Home app.
    * You can also use `Google Assistant` and use voice to control your device.

</details>

<details>
<summary>RainMaker</summary>

* Requirements:
    * Latest ESP RainMaker app on an Apple Device.
* Setup:
    * In the ESP RainMaker app, go to devices
    * Click the `+ Add` Button.
    * Scan the QR code.
    * You might be asked to scna the QR code again or enter the setup code manually.
    * The device setup should start.
    * In about 2 minutes, the app should show that the device has been added successfully.
* Control:
    * You should be able to control the device using the ESP RainMaker app.

</details>

<details>
<summary>Samsung</summary>

* Requirements:
    * Latest Smart Things app on an Android Device.
    * One of these devices already setup in your network:
        * AOTech Smart Things Hub
* Setup:
    * In the Smart Things app, go to devices
    * Click the `+ Add` Button, and select `New device`.
    * Scan the QR code or enter the setup code manually.
    * The device setup should start.
    * In about a minute, the app should show that the device has been added successfully.
* Control:
    * You should be able to control the device using the Smart Things app.

</details>

## Device Functionality

### Indicators

* **Setup mode**: LED shows a breathing pattern, about 2000 milliseconds per cycle, with green color.
* **Setup started**: LED shows a breathing pattern, about 1000 milliseconds per cycle, with white color.
* **Setup complete**: LED shows the default state of the device and stops any ongoing patterns.

### Factory Reset

* Power off the device. Wait for 2 seconds. Power on the device. Wait for 2 seconds.
* Do this power cycle 3 times.
* The device will then reboot and enter setup mode.

