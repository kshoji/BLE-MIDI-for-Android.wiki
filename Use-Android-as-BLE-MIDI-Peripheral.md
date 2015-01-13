`Peripheral` means `act as BLE MIDI Device`.

At first, create `BleMidiPeripheralProvider` instance with `Context`
```java
import jp.kshoji.blemidi;

public class SampleActivity extends Activity {

BleMidiPeripheralProvider bleMidiPeripheralProvider;

@Override
public void onCreate(final Bundle savedInstanceState) {
    bleMidiPeripheralProvider = new BleMidiPeripheralProvider(this);
}

...
```

And then, setup the event listeners.
**Note:** These event listeners' `onMidi...` method will be called from a `Thread` not on the `UI thread`.
When you want to change the UI objects(update ListView or something), send a message with a `Handler`.

```java
// Listener for Device connection
bleMidiPeripheralProvider.setOnMidiDeviceAttachedListener(new OnMidiDeviceAttachedListener() {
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
bleMidiPeripheralProvider.setOnMidiDeviceDetachedListener(new OnMidiDeviceDetachedListener() {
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

Now, call `startAdvertising` method to start the BLE MIDI device functions.

```java
bleMidiPeripheralProvider.startAdvertising(); // starts the peripheral function
```