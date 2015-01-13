 `Central` means `BLE MIDI Device's client`.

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

And then, setup the event listeners.
**Note:** These event listeners' `onMidi...` method will be called from a `Thread` not on the `UI thread`.
When you want to change the UI objects(update ListView or something), send a message with a `Handler`.

```java
// Listener for Device disconnection
bleMidiCentralProvider.setOnMidiDeviceAttachedListener(new OnMidiDeviceAttachedListener() {
    @Override
    public void onMidiInputDeviceAttached(MidiInputDevice midiInputDevice) {
        // attach the MIDI Input Listener(defined at below)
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

// Listener for MIDI Event
OnMidiInputEventListener onMidiInputEventListener = new OnMidiInputEventListener() {
    @Override
    public void onMidiNoteOn(MidiInputDevice sender, int channel, int note, int velocity) {
        // TODO process note on event
    }

    // TODO implement other method
    ...
}

...
```

Now, call `startScanDevice` method to scan the BLE MIDI devices.

```java
bleMidiCentralProvider.startScanDevice(30000); // scan device 30 seconds(30000 milli seconds).
```