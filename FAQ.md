# Frequently Asked Questions

## I already have A2M. How do I move to Pianoscribe?

Install Pianoscribe, then launch it once before uninstalling A2M. Pianoscribe migrates reusable settings and compatible managed data when possible. Confirm that Pianoscribe works, then uninstall A2M if you no longer need it. Existing MIDI files are unaffected.

## Is Pianoscribe only for piano?

The current engine is structured around all 88 piano pitches plus sustain and soft-pedal events. Other sounds may produce output, but that is not broad instrument support.

## Is my recording uploaded?

No. Transcription runs locally. Pianoscribe can still use the internet for its model, optional GPU components, update checks, or an update download. See [Privacy, Networking and Security](Privacy-Networking-and-Security).

## Do I need a GPU?

No. CPU is the normal starting point. CUDA and DirectML are optional execution providers for the same transcription engine.

## Does GPU mode improve accuracy?

It does not select a different model. Provider-specific floating-point differences are possible, but GPU mode is an execution choice, not a more accurate engine.

## How fast is it?

Processing time depends on recording length, provider, settings, session startup, CPU, GPU, drivers, and batching. Test representative files on the computer that will run Pianoscribe rather than relying on a universal ratio.

## How accurate is it?

There is no honest single percentage for every piano, room, microphone, mix, or musical style. See [Worked Example and Validation](Results-and-Validation) for one fully inspectable input/output example and exact metric definitions, and [Accuracy, Limitations and Best Results](Accuracy-Limitations-and-Best-Results) for practical interpretation.

## Why are note endings often harder than starts?

A note attack can create a distinct transient. Its release may be obscured by resonance, sustain pedal, reverb, and nearby notes. Onset and offset quality should therefore be inspected separately.

## What happens to velocities and pedals?

Expressive mode writes predicted note velocities. Uniform mode replaces them with one chosen value. Pedal export can be disabled; when enabled, decoded sustain and soft-pedal symbols are written as CC64 and CC67. The current model does not produce sostenuto CC66.

## Why did my output get `_2`?

Pianoscribe preserves an existing MIDI file by choosing the next unused suffix.

## Can I stop a conversion?

Yes. Cancellation is cooperative and checked at safe points, so the current operation may take a moment to return.
