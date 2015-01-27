Some BLE MIDI devices may request `Pairing`. If the App needs connection with such devices, enable the `Pairing` feature on the library. <br />
If this `Pairing` feature enabled, the pairing process will begin when the device will first attached.<br />

The configuration method is below,
- `BleMidiCentralProvider.setRequestPairing(boolean needsPairing)`
- `BleMidiPeripheralProvider.setRequestPairing(boolean needsPairing)`

This feature is disabled by default.
