`Central` means `BLE MIDI Device's client`.

## Modify the manifest file
To enable the Bluetooth feature on the App, add these permissions and feature on the `AndroidManifest.xml`.

```xml
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />

    <uses-feature android:name="android.hardware.bluetooth_le" android:required="true" />
```

## Initialise Library

At first, create `BleMidiCentralProvider` instance with `Context`

```java
import jp.kshoji.blemidi;

public class SampleActivity extends Activity {

BleMidiCentralProvider bleMidiCentralProvider;

@Override
public void onCreate(final Bundle savedInstanceState) {
    bleMidiCentralProvider = new BleMidiCentralProvider(this);
}

...
```

## Find Devices

Now, call `startScanDevice` method to scan the BLE MIDI devices.

```java
bleMidiCentralProvider.startScanDevice(30000); // scan device 30 seconds(30000 milli seconds).
```

Set the argument to zero or minus value, the library keep scanning device infinitely.

```java
bleMidiCentralProvider.startScanDevice(0); // scan device forever
```

Stop the scanning manually, call `stopScanDevice` method.

```java
bleMidiCentralProvider.stopScanDevice(); // stop scanning device
```

## Event Listeners for Connection / Disconnection

Attach the `OnMidiDeviceAttachedListener` and `OnMidiDeviceDetachedListener` instance to the `BleMidiCentralProvider`.

```java
// Listener for Device disconnection
bleMidiCentralProvider.setOnMidiDeviceAttachedListener(new OnMidiDeviceAttachedListener() {
    @Override
    public void onMidiInputDeviceAttached(MidiInputDevice midiInputDevice) {
        // attach the MIDI Input Listener
        midiInputDevice.setOnMidiInputEventListener(onMidiInputEventListener);

        // TODO process event
    }

    @Override
    public void onMidiOutputDeviceAttached(MidiOutputDevice midiOutputDevice) {
        // TODO process event
    }
});

// Listener for Device disconnection
bleMidiCentralProvider.setOnMidiDeviceDetachedListener(new OnMidiDeviceDetachedListener() {
    @Override
    public void onMidiInputDeviceDetached(MidiInputDevice midiInputDevice) {
        // TODO process event
    }

    @Override
    public void onMidiOutputDeviceDetached(MidiOutputDevice midiOutputDevice) {
        // TODO process event
    }
});

...
```

## Receive MIDI Events

Attach the `OnMidiInputEventListener` instance to the `MidiInputDevice`.
**Note:** These event listeners' `onMidi...` method will be called from a `Thread` not on the `UI thread`.
When you want to change the UI objects(update ListView or something), send a message with a `Handler`.

```java
// Listener for MIDI Event
OnMidiInputEventListener onMidiInputEventListener = new OnMidiInputEventListener() {
    @Override
    public void onMidiNoteOn(MidiInputDevice sender, int channel, int note, int velocity) {
        // TODO process note on event
    }

    // TODO implement other methods
    ...
}

...

midiInputDevice.setOnMidiInputEventListener(onMidiInputEventListener);

...
```

## Send MIDI Events

Use `MidiOutputDevice` instance's methods to send MIDI events.

```java
noteOnButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        // MIDI Note On
        midiOutputDevice.sendMidiNoteOn(channel, note, velocity);
    }
}

...
```

## Disconnect Device

Call the `BleMidiCentralProvider.disconnectDevice()` method with an argument `MidiInputDevice` or `MidiOutputDevice`.

```java
bleMidiCentralProvider.disconnectDevice(midiOutputDevice);
```

## Terminate using the library

Call `BleMidiCentralProvider.terminate()` method at the Activity's `onDestroy()` method.

```java
@Override
protected void onDestroy() {
    super.onDestroy();

    if (bleMidiCentralProvider != null) {
        bleMidiCentralProvider.terminate();
    }

    ...
}
```
