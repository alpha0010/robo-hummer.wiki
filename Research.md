# Research

Neural Net:
   Tensor Flow:


Other Libraries:
- [LibROSA](https://github.com/librosa/librosa)
  * Simple (three lines of code) frequency extraction.
  * Slow-ish; 10 seconds of audio takes about 1 second of processing.
- [Marsyas](https://github.com/marsyas/marsyas)
  * Both low (C++) and high (DSL) interfaces.
  * Built In algorithm for guessing fundamental frequency/pitch.
  * Fast; 40 seconds of audio take about 1 second of processing.
- [The STK](https://github.com/thestk/stk)
  * Used for creating audio output from MIDI (or SKINI) messages
  * Could be used for creating nice output.
  * Ambiguous licensing (?) (some public domain, some "covered by various [unknown] patents")
- [Essentia](https://github.com/MTG/essentia)
  * Takes a while to install whole library
  * Parts of the library ([extractors](https://github.com/MTG/essentia/blob/master/doc/sphinxdoc/extractors_out_of_box.rst)) can be used to run analysis (from command line) without needing full library. (Easy to do compute polyphonic tones as well).
  * C++ with python bindings.
  * aGPL license
Core Algorthm: