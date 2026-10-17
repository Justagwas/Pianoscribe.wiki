# Pianoscribe documentation

Pianoscribe turns piano recordings into MIDI: a file of musical notes you can edit and arrange in music or notation software. Use it to preserve an improvised idea, study a passage, or work on an arrangement. Clear solo piano recordings provide the best starting point.

Choose how to keep note dynamics and pedals, then convert and review the result. CPU resource settings let you balance transcription with other work; compatible graphics cards can provide optional GPU processing.

![Pianoscribe audio-to-MIDI pipeline](https://raw.githubusercontent.com/wiki/Justagwas/Pianoscribe/assets/pipeline-overview.svg)

Transcription runs locally on your computer. With your permission, Pianoscribe may connect to the internet to download its model, optional GPU components, or application updates. Your source recording is not uploaded for transcription.

## Start here

- **Convert a recording:** [Quick Start](Quick-Start)
- **Learn how Pianoscribe works:** [How Pianoscribe Works](How-Pianoscribe-Works)
- **Review a worked example:** [Worked Example and Validation](Results-and-Validation)
- **Improve transcription quality:** [Accuracy, Limitations and Best Results](Accuracy-Limitations-and-Best-Results)
- **Review supported files and outputs:** [Input and Output Files](Input-and-Output-Files)
- **Resolve common issues:** [Troubleshooting](Troubleshooting)

## Explore the process

The documentation covers the full processing path from decoded audio through spectral analysis, model inference, interval decoding, timing refinement, section stitching, and final MIDI construction. Each concept is presented visually before the underlying implementation is explained.

- [Audio Processing Pipeline](Audio-Processing-Pipeline)
- [Pianoscribe Piano Engine](Pianoscribe-Piano-Engine)
- [From Model Output to MIDI](From-Model-Output-to-MIDI)
- [CPU and GPU Acceleration](CPU-and-GPU-Acceleration)
- [Developer Architecture](Developer-Architecture)

## Documentation scope

These pages describe the current Pianoscribe project as a whole: what users give it, how the transcription process works, what it produces, how to interpret the result, where its limits are, and how the implementation is organized. Version-sensitive details are identified where they matter.
