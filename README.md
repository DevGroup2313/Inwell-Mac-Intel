Inkwell 7.54 for the Mac (Intel)
================================

WHAT IS HERE
------------
- Releases: the ready-made 7.54 app, built by GitHub from this kit (the newest "Inkwell 7.54 for Mac"; take the
  Intel .dmg). Open it, drag Inkwell into Applications, and follow "READ ME FIRST (Mac).txt".
- builds/: the ready-made 7.52 Mac app for an Intel Mac, made in October (unzip, drag Inkwell.app to
  Applications). A 7.54 zip was not made here this time; the release above is 7.54.
- The build kit: the same files GitHub Actions builds from
  (.github/workflows/build-mac.yml). A push to main builds again
  and publishes the result as a release of this repository.
- WORKFLOW build-mac.yml (copy).txt: the workflow as a plain text file.
- INKWELL_HANDOFF_v7p*.txt: the notes from each version, newest last.
- LICENCE.txt: all rights reserved; no licence is granted.

Look for "v7.54" beside the date at the top of Inkwell to know this
version is running.

New in 7.54: two engines for the writing model, as Ingenium carries them. The proven engine,
llama.cpp b12833 (the one 7.53 carries), stays the default and runs the measured writing model as
before. Beside it, a newer engine, llama.cpp b13581, runs only a model the proven one cannot read,
such as MiniCPM5 15B brought in with "Import a .gguf file". Both engines are now fixed by their
release and checked by their fingerprint when GitHub builds the app. llama.cpp b13581
has no Intel Mac release of its own, so the build compiles it from its source, checked by its commit. See INKWELL_HANDOFF_v7p54.txt.

New in 7.53: the sticky notes gain four papers, Clavis's Hydrangea, Orchid, Lilac grey and Wisteria,
each with its own deep night; Gilt's night is now Clavis's champagne taupe. The other papers are
unchanged. Also the corrector's Stage G8 (commas and tense). The Mac app: one Inkwell in the Dock
(the companion server showed as a second one since 7.50), and the true 3D wax seal as its icon, round
and at its full size on macOS 26. See INKWELL_HANDOFF_v7p53.txt.

The workflow builds both the Intel and the Apple Silicon app; the Intel one is the one for this repository's Mac (the 2019 MacBook Pro).
