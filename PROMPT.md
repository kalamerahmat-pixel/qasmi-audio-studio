MASTER DEVELOPMENT PROMPT

QASMI AUDIO STUDIO

Professional Browser-Based Digital Audio Workstation

Act as a senior audio software engineer, DSP engineer, AI engineer and full-stack developer.

Build a production-oriented, browser-based Digital Audio Workstation (DAW) called QASMI AUDIO STUDIO.

The application must be inspired by the workflow and capabilities of BandLab, while having its own original interface, branding and implementation.

PLATFORM:

- Web application
- Desktop and Android browser support
- Installable PWA
- Offline and Cloud AI audio processing

PRIMARY OBJECTIVE:

Build an actual working online music and audio production studio. Do not create a static UI prototype. Every advertised control must perform a real operation.

MODULE 1: STUDIO DASHBOARD

Create a professional dashboard containing:

- Create New Project
- Recent Projects
- My Recordings
- My Audio Files
- Instrument Library
- Sound Effects
- Templates
- Exported Audio
- Cloud Projects
- Offline Projects

Allow users to create, rename, duplicate and delete projects.

MODULE 2: MULTITRACK DAW

Build a professional multitrack editor.

Features:

- Unlimited tracks subject to device resources
- Audio track
- MIDI track
- Instrument track
- Vocal track
- Drum track
- Master track
- Track mute and solo
- Track volume
- Track pan
- Track arm for recording
- Track grouping
- Track color
- Track naming
- Timeline zoom
- Horizontal scrolling
- Snap to grid
- Loop playback
- Selection and region editing
- Copy, paste and duplicate
- Split and merge
- Undo and redo

Display real-time audio waveforms.

MODULE 3: RECORDING ENGINE

Implement browser microphone recording using MediaRecorder and AudioWorklet where appropriate.

Include:

- Microphone selection
- Input monitoring
- Recording level meter
- Input gain
- Multiple takes
- Punch-in and punch-out
- Count-in
- Metronome
- Recording timer
- Sample rate selection
- Recording quality selection

Handle microphone permissions and device disconnection properly.

MODULE 4: PROFESSIONAL AUDIO EFFECTS

Implement real DSP effects.

A. Equalizer:

- 3-band EQ
- 5-band EQ
- 10-band EQ
- Parametric EQ
- High-pass filter
- Low-pass filter

B. Dynamics:

- Compressor
- Limiter
- Expander
- Noise Gate
- Multiband Compressor

C. Vocal Effects:

- De-Esser
- Pitch Correction
- Vocal Presence
- Warm Vocal
- Deep Vocal
- Bright Vocal
- Stereo Vocal

D. Spatial Effects:

- Reverb
- Delay
- Echo
- Chorus
- Flanger
- Phaser
- Stereo Width

E. Additional:

- Saturation
- Distortion
- Exciter
- Bass Boost
- Transient Shaper
- Auto Gain

Each effect must have working controls, bypass, presets and adjustable parameters.

Support effect chains and drag-and-drop effect ordering.

MODULE 5: MASTERING ENGINE

Implement a mastering chain:

Input → EQ → Compressor → Saturation → Stereo Processing → Limiter → Export.

Create mastering profiles:

1. Studio Master
2. YouTube Master
3. Podcast Master
4. Broadcast Master
5. Cinematic Master
6. Natural Vocal Master
7. High Dynamic Range Master

Include:

- Integrated LUFS measurement
- True Peak measurement
- RMS measurement
- Loudness normalization
- Peak limiter
- Clipping detection
- Before and after comparison

Do not force one loudness target on every project. Allow user-defined mastering targets.

MODULE 6: VIRTUAL INSTRUMENTS

Implement:

- Piano
- Keyboard
- Synthesizer
- Bass
- Drum Kit
- Electronic Drum Machine
- Pad Synth
- Sampler
- MIDI Piano Roll
- MIDI note editing
- Velocity control

Use Web Audio-compatible synthesis or licensed sample libraries.

MODULE 7: AI AUDIO PROCESSING

Create a cloud AI processing service.

Features:

- AI Noise Reduction
- Background Noise Removal
- Voice Isolation
- Speech Enhancement
- Vocal Clarity
- Room Echo Reduction
- Audio Restoration
- Automatic Leveling
- AI Mastering

Use suitable pretrained models and actual inference services.

Implement job status, progress, cancellation and error handling.

Do not simulate AI processing with simple EQ presets.

MODULE 8: OFFLINE AUDIO PROCESSING

Implement local processing using:

- Web Audio API
- AudioWorklet
- IndexedDB
- FFmpeg WASM where appropriate

The following must work without an internet connection after the application and required assets are cached:

- Import supported audio
- Record audio
- Edit tracks
- Apply local effects
- Save projects
- Export supported formats

Cloud AI features must clearly indicate when internet access is required.

MODULE 9: AUDIO IMPORT AND EXPORT

Import:

- WAV
- MP3
- M4A
- FLAC
- OGG

Export:

- WAV 16-bit
- WAV 24-bit
- WAV 32-bit float
- MP3 128 kbps
- MP3 192 kbps
- MP3 256 kbps
- MP3 320 kbps
- FLAC

Sample rates:

- 44.1 kHz
- 48 kHz
- 96 kHz where supported

Export stereo or mono.

Use actual encoding and validate the exported files.

MODULE 10: PROJECT STORAGE

Create a project management system.

Each project should preserve:

- Track arrangement
- Audio references
- MIDI events
- Effect settings
- Mixer settings
- Tempo
- Time signature
- Markers
- Automation
- Mastering settings

Use IndexedDB for local project storage.

Use PostgreSQL and cloud object storage for cloud projects.

Implement autosave and recovery from unexpected browser shutdowns.

MODULE 11: USER INTERFACE

Design language:

- Professional dark studio
- Charcoal and black background
- Purple and electric blue accents
- Modern typography
- Clean channel strips
- Waveform-based timeline
- Professional meters
- Resizable panels
- Keyboard shortcuts
- Responsive touch controls

Desktop:
Use a multitrack timeline with a mixer and effects panel.

Mobile:
Use a simplified responsive interface with track selection, bottom navigation and touch-friendly controls.

MODULE 12: SECURITY AND PERFORMANCE

- Secure authentication
- Protected cloud files
- Signed upload and download URLs
- File type validation
- File size limits
- Audio processing resource limits
- API rate limiting
- Secure secret management
- Background processing for large files
- Memory management
- Web Worker usage for heavy non-real-time tasks

Never expose API secrets in frontend code.

MODULE 13: TESTING

Test:

- Audio recording
- Audio import
- Multitrack synchronization
- Effect processing
- Effect bypass
- Project saving
- Project recovery
- Offline operation
- Cloud processing
- Audio export
- Android browser compatibility
- Desktop browser compatibility

DEVELOPMENT MILESTONES

PHASE 1:
Build dashboard, studio UI, audio import, waveform and playback.

PHASE 2:
Implement recording, multitrack editing and mixer.

PHASE 3:
Implement EQ, compressor, reverb, delay, limiter and effect chains.

PHASE 4:
Implement mastering and export.

PHASE 5:
Implement MIDI, instruments and drum machine.

PHASE 6:
Implement cloud AI processing and offline project synchronization.

PHASE 7:
Security, testing, performance optimization and deployment.

DELIVERABLES:

1. Complete source code.
2. Working responsive web application.
3. Audio processing engine.
4. Backend API.
5. Database schema.
6. Cloud processing architecture.
7. Offline PWA.
8. Installation documentation.
9. Testing documentation.
10. Deployment instructions.

Do not leave buttons non-functional.
Do not use fake waveforms.
Do not simulate audio effects.
Do not claim features are complete until tested.

Build incrementally, test each module and maintain a working application after every development phase.
