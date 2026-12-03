Optional engine and effects samples
===================================

Add CC0 or properly licensed WAV files with these exact names:

  engine_idle.wav  loop recorded at idle
  engine_mid.wav   loop recorded at medium RPM
  engine_high.wav  loop recorded at high RPM
  skid.wav         loopable tyre skid
  horn.wav         a short horn recording

Set Settings > Engine sound to Samples, or set AUDIO_MIX.defaults.engineMode
to 'samples' in index.html. The engine uses the three RPM loops together, or
falls back to synthesis if any loop is unavailable. Skid and horn each fall
back independently. Keep loop boundaries clean and use similar levels across
the three engine files. The WAV files in this directory are Git-ignored.
List the source, author, and licence in README.md before distributing samples.
