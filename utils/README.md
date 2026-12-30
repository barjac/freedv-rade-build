# Utilities

Tools for testing and development, mostly for people running more than one
FreeDV build (slots, see freedv-slot). Regular users don't need these:
see the main README.md.

Run each one without arguments for its full usage.

## rade-ab: compare two builds' decoders
If you have more than one build slot (see freedv-slot), 'rade-ab' decodes the same off-air recording with each slot's RADE decoder, so you can listen to them side by side without restarting FreeDV:

    'freedv-rade-build/utils/rade-ab ~/FDV_FromRadio_....wav t2 rv1test'

Record the received signal with FreeDV's Record From Radio. You get NAME-t2.wav and NAME-rv1test.wav, which can be dragged into Audacity as two lined-up tracks, and NAME-ab.wav (stereo, first slot left, second right). For RADE V2 the decoded files keep the recording's timeline, with silence where the decoder had no sync (as FreeDV would play it), so the recording itself can go on a third track and lines up. It also writes NAME-t2-labels.txt (one per slot): in Audacity use File > Import > Labels... to mark each part with no sync and why sync was lost (timing jump, frequency jump, signal lost, end of over). Add '--v1' for a RADE V1 recording. It needs sox.
