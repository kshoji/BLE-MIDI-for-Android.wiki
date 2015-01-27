Some BLE MIDI devices may request `Pairing`. If the App needs connection with such devices, enable the `Pairing` feature on the library. <br />
If this `Pairing` feature enabled, the pairing process will begin when the device will first attached.<br />

The configuration method is below,
- `BleMidiCentralProvider.setRequestPairing(boolean needsPairing)`
- `BleMidiPeripheralProvider.setRequestPairing(boolean needsPairing)`

This feature is disabled by default.

## Limitations for JellyBean MR2
At Android SDK API Level 18, there is no `Bluetooth pairing` feature.<br />
The configuration method can be called, but it's ignored at API Level 18 devices. 