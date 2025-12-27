# Agent Subsystems - Detailed Design

## Overview

SoundPro employs six autonomous agents coordinated through a central message bus. Each agent operates independently with specialized responsibilities while sharing knowledge through a unified database.

---

## Agent Communication Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Message Bus (Event-Driven)                 │
│  Protocol: Publish/Subscribe with Priority Queue            │
│  • Real-time events (high priority): Audio dropouts, peaks  │
│  • User actions (medium): Edit operations, parameter changes│
│  • Background tasks (low): Analysis, optimization           │
└─────────────────────────────────────────────────────────────┘
                           ↕
┌─────────────────────────────────────────────────────────────┐
│                  Shared Knowledge Database                   │
│  • User Preferences (mixing style, workflow patterns)       │
│  • Learned Patterns (successful EQ settings, comp ratios)   │
│  • Calibration Data (room measurements, speaker profiles)   │
│  • Compliance History (past certification results)          │
│  Storage: SQLite + Vector Embeddings (for semantic search)  │
└─────────────────────────────────────────────────────────────┘
```

---

## 1. Editing Agent

### Core Responsibilities
1. **Transient Detection**
   - Identify note onsets, drum hits, vocal consonants
   - Adaptive threshold algorithm (adjusts to signal dynamics)
   - Multi-band analysis (separate detection for bass, mids, highs)

2. **Beat/Bar Alignment**
   - Tempo detection using autocorrelation
   - Beat tracking with Bayesian inference
   - Downbeat detection for bar alignment
   - Grid quantization suggestions (preserve groove vs. strict timing)

3. **Intelligent Clip Arrangement**
   - Analyze clip similarity (spectral fingerprinting)
   - Suggest alternative take ordering
   - Detect duplicate regions (copy-paste optimization)

4. **Vocal Comping Assistance**
   - Rate each take by: pitch accuracy, timing, dynamic range, noise floor
   - Suggest best sections from multiple takes
   - Auto-generate crossfades at phrase boundaries

### Input/Output Specification

**Inputs:**
```json
{
  "audioData": "float32 array (samples x channels)",
  "sampleRate": 48000,
  "trackMetadata": {
    "type": "vocal | drums | bass | guitar | keys",
    "tempo": 120.0,
    "timeSignature": "4/4"
  },
  "userPreferences": {
    "quantizeStrength": 0.0-1.0,
    "transientSensitivity": 0.0-1.0
  }
}
```

**Outputs:**
```json
{
  "transients": [
    {"time": 1.234, "confidence": 0.95, "type": "onset"},
    {"time": 1.567, "confidence": 0.88, "type": "peak"}
  ],
  "beatGrid": {
    "tempo": 120.5,
    "downbeats": [0.0, 2.0, 4.0],
    "beats": [0.0, 0.5, 1.0, 1.5, 2.0]
  },
  "compSuggestions": [
    {
      "sourceClip": "take-3",
      "region": {"start": 10.0, "end": 15.0},
      "score": 0.92,
      "reason": "Best pitch accuracy, minimal noise"
    }
  ]
}
```

### Tools & Algorithms

| Tool | Purpose | Implementation |
|------|---------|----------------|
| **Librosa** | Onset detection, beat tracking | Python library |
| **Essentia** | Audio feature extraction | C++ with Python bindings |
| **Madmom** | Beat/downbeat tracking | Neural network models |
| **Demucs** | Source separation (vocal isolation) | PyTorch model |
| **DTW** | Dynamic time warping (alignment) | Custom C++ implementation |

### Agent State Machine

```
Idle → Listening for Edit Events
  ↓
User Selects Clip → Analyze Audio
  ↓
Transient Detection → Store Markers
  ↓
User Requests Comp → Rate All Takes
  ↓
Generate Suggestions → Present to User
  ↓
User Approves → Apply Edits → Store Pattern to Knowledge DB
  ↓
Return to Idle
```

---

## 2. Mixing/Mastering Agent

### Core Responsibilities
1. **Automatic Gain Staging**
   - Analyze all tracks, calculate optimal clip gain
   - Target: -18 dBFS average, -6 dBFS peak per track
   - Maintain inter-track level balance

2. **Frequency Balance Analysis**
   - Spectral analysis of mix vs. reference track
   - Identify frequency masking issues
   - Suggest EQ adjustments (e.g., "Cut 400 Hz on guitar by -3 dB")

3. **Stereo Width Optimization**
   - Analyze stereo correlation (phase coherence)
   - Suggest panning adjustments for clarity
   - Detect mono-compatibility issues

4. **Reference Track Matching**
   - Compare mix to user-provided reference
   - Match tonal balance, loudness, dynamics
   - Generate plugin chains to achieve target sound

### Input/Output Specification

**Inputs:**
```json
{
  "tracks": [
    {
      "id": "track-1",
      "type": "vocal",
      "audioSummary": {
        "rmsLevel": -18.5,
        "peakLevel": -3.2,
        "spectralCentroid": 2500.0
      }
    }
  ],
  "referenceTrack": {
    "audioFile": "path/to/reference.wav",
    "targetLoudness": -14.0  // LUFS
  },
  "mixingGoal": "radio-ready | cinematic | natural"
}
```

**Outputs:**
```json
{
  "gainAdjustments": [
    {"trackId": "track-1", "clipGain": -2.5},
    {"trackId": "track-2", "clipGain": +1.0}
  ],
  "eqSuggestions": [
    {
      "trackId": "track-1",
      "plugin": "Parametric EQ",
      "settings": [
        {"freq": 400, "gain": -3.0, "q": 1.5, "type": "bell"},
        {"freq": 8000, "gain": +2.0, "q": 0.7, "type": "shelf"}
      ]
    }
  ],
  "compressionSettings": [
    {
      "trackId": "track-1",
      "threshold": -18.0,
      "ratio": 4.0,
      "attack": 10.0,
      "release": 100.0
    }
  ],
  "spatialSuggestions": [
    {"trackId": "guitar-L", "pan": -40},
    {"trackId": "guitar-R", "pan": +40}
  ]
}
```

### Tools & Algorithms

| Tool | Purpose | Implementation |
|------|---------|----------------|
| **FFT/STFT** | Spectral analysis | FFTW library |
| **Match EQ** | Reference track matching | Custom neural network |
| **LUFS Meter** | Loudness measurement | libebur128 |
| **Stereo Analyzer** | Correlation, phase | Custom DSP |
| **Mixing Style Transfer** | AI-based chain suggestion | PyTorch model trained on pro mixes |

### Machine Learning Model

**Training Data:**
- 10,000+ professionally mixed tracks (stems + master)
- Genre labels (rock, pop, hip-hop, classical, etc.)
- Mixing engineer credits (to learn individual styles)

**Model Architecture:**
- Input: Multi-track spectral features (STFT, MFCC, chroma)
- Encoder: Convolutional layers (extract mixing patterns)
- Decoder: Predicts plugin parameters (EQ, compression, reverb)
- Output: JSON plugin chain configuration

**Inference:**
- User uploads reference track or selects genre
- Model generates suggested plugin settings
- User can accept, modify, or reject suggestions

---

## 3. Compliance Agent (CTS/THX/ISO)

### Core Responsibilities
1. **Real-Time Monitoring**
   - Continuous LUFS/true-peak metering during playback
   - Spectral balance validation (frequency response within spec)
   - Dynamic range measurement (crest factor, DR meter)

2. **Standard Validation**
   - Compare measured values to target standard thresholds
   - Log violations with timestamps
   - Alert user when specs are exceeded

3. **Report Generation**
   - PDF/HTML certification documents
   - Include: session metadata, measurement plots, pass/fail status
   - Digitally sign reports (SHA-256 hash + user signature)

4. **Auto-Correction Suggestions**
   - If mix fails spec, suggest corrective actions
   - Example: "Peak exceeds -1 dBTP → Apply limiter with -0.5 dB ceiling"

### Supported Standards

| Standard | Metrics | Thresholds |
|----------|---------|------------|
| **EBU R128** | Integrated loudness, LRA, true-peak | -23 LUFS ±1, TP < -1 dBTP |
| **ATSC A/85** | Integrated loudness | -24 LKFS ±2 |
| **THX Cinema** | Reference level, RT60, noise floor | 85 dB SPL @ -20 dBFS, RT60 < 0.5s, NC < 30 |
| **AVIXA CTS** | STI, %ALcons, SNR | STI > 0.6, ALcons < 10%, SNR > 25 dB |
| **ISO 3382** | RT60, C50, D50 | Room-dependent targets |

### Input/Output Specification

**Inputs:**
```json
{
  "audioStream": "real-time float32 buffer",
  "standard": "EBU-R128 | ATSC-A85 | THX | AVIXA-CTS | ISO-3382",
  "sessionMetadata": {
    "title": "Project Name",
    "engineer": "John Doe",
    "date": "2025-12-05"
  }
}
```

**Outputs:**
```json
{
  "complianceScore": 95,
  "measurements": {
    "integratedLoudness": -23.2,
    "loudnessRange": 8.5,
    "truePeak": -1.2,
    "rt60": {"500Hz": 0.38, "1kHz": 0.35},
    "sti": 0.72
  },
  "violations": [
    {
      "timestamp": "00:03:45",
      "metric": "truePeak",
      "measured": -0.8,
      "threshold": -1.0,
      "severity": "critical"
    }
  ],
  "suggestions": [
    "Apply true-peak limiter with -0.5 dB ceiling on master track"
  ],
  "reportUrl": "path/to/certification_report.pdf"
}
```

### Real-Time Monitoring UI

```
┌─────────────────────────────────────────────────────────────┐
│               Compliance Dashboard (Live)                    │
├─────────────────────────────────────────────────────────────┤
│  Standard: EBU R128                                          │
│                                                              │
│  Integrated Loudness: -23.2 LUFS  [━━━━━━━━━━] ✓ PASS       │
│  Loudness Range:       8.5 LU     [━━━━━━━━━━] ✓ PASS       │
│  True Peak:           -1.2 dBTP   [━━━━━━━━━━] ✓ PASS       │
│                                                              │
│  Violations: 1 (see log)                                     │
│  Last Check: 00:03:45 - Peak exceeded -1.0 dBTP              │
│                                                              │
│  [Generate Report] [Auto-Correct] [Settings]                │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Room Calibration Agent

### Core Responsibilities
1. **Automated Speaker Calibration**
   - Play test signals (sine sweep, MLS, pink noise)
   - Capture microphone response
   - Calculate correction EQ for each speaker

2. **Room Acoustic Analysis**
   - Measure RT60 across frequency bands
   - Identify room modes (resonances)
   - Calculate STI for speech intelligibility

3. **Monitoring Environment Validation**
   - Verify reference level (85 dB SPL @ -20 dBFS for THX)
   - Check stereo/surround speaker alignment (time, level, phase)
   - Validate bass management settings

4. **Correction Filter Generation**
   - Generate minimum-phase EQ filters
   - Apply delay alignment for speakers
   - Store calibration profiles (multiple listening positions)

### Measurement Process

```
1. USER SETUP
   → Place measurement mic at listening position
   → Select speaker configuration (stereo, 5.1, 7.1.4)
   → Choose test signal type (sine sweep recommended)

2. SIGNAL GENERATION
   → Agent plays 20 Hz – 20 kHz swept sine (10 seconds)
   → Repeats for each speaker individually
   → Records mic response

3. ANALYSIS
   → Compute impulse response (deconvolution)
   → Extract frequency response (FFT)
   → Calculate RT60 (Schroeder integration)
   → Identify peaks/nulls (room modes)

4. CORRECTION
   → Design parametric EQ filters (flatten response)
   → Apply delay compensation (align speakers)
   → Calculate subwoofer crossover (80 Hz THX standard)

5. VERIFICATION
   → Re-measure with corrections applied
   → Compare before/after frequency response
   → Store calibration profile
```

### Input/Output Specification

**Inputs:**
```json
{
  "microphoneCalibration": "path/to/mic.cal",
  "speakerConfig": "stereo | 5.1 | 7.1.4 | custom",
  "roomDimensions": {
    "length": 5.0,
    "width": 4.0,
    "height": 2.5,
    "unit": "meters"
  },
  "testSignal": "sine-sweep | mls | pink-noise"
}
```

**Outputs:**
```json
{
  "calibrationProfile": {
    "name": "Studio A - Position 1",
    "date": "2025-12-05",
    "speakers": [
      {
        "id": "left",
        "frequencyResponse": [[20, -3.2], [100, -1.5], [1000, 0.0]],
        "eqCorrection": [
          {"freq": 80, "gain": +3.0, "q": 1.5},
          {"freq": 200, "gain": -2.5, "q": 2.0}
        ],
        "delay": 0.0  // ms
      }
    ],
    "roomAcoustics": {
      "rt60": {"125Hz": 0.45, "500Hz": 0.38, "1kHz": 0.35},
      "roomModes": [45, 68, 90],  // Hz
      "noiseFloor": 28  // dB SPL
    }
  },
  "beforeAfterPlot": "path/to/calibration_plot.png"
}
```

### Tools & Algorithms

| Tool | Purpose | Implementation |
|------|---------|----------------|
| **Swept Sine** | Impulse response measurement | Custom signal generator |
| **FFT** | Frequency domain analysis | FFTW |
| **Schroeder Integration** | RT60 calculation | Custom algorithm |
| **Minimum-Phase EQ** | Correction filter design | Hilbert transform |
| **FIR Designer** | Linear-phase EQ (optional) | Parks-McClellan algorithm |

---

## 5. Workflow Automation Agent

### Core Responsibilities
1. **Macro Recording**
   - Observe user action sequences
   - Store as replayable macros
   - Parameterize repeated actions (e.g., "apply to all tracks")

2. **Batch Processing**
   - Execute operations on multiple files/tracks simultaneously
   - Examples: Normalize audio, apply EQ, export stems

3. **Session Template Creation**
   - Capture session structure (track layout, routing, plugins)
   - Save as reusable template
   - Include default settings (sample rate, buffer size, etc.)

4. **Intelligent Suggestions**
   - Detect repetitive user actions
   - Suggest creating a macro
   - Learn from past workflows

### Macro Language (Lua-Based)

```lua
-- Example: Normalize all audio tracks to -18 dBFS
function normalize_all_tracks()
  local tracks = session.get_audio_tracks()
  for _, track in ipairs(tracks) do
    local peak = track:get_peak_level()
    local gain = -18.0 - peak  -- calculate required gain
    track:set_clip_gain(gain)
  end
  print("Normalized " .. #tracks .. " tracks")
end
```

### Batch Processing Example

**Task:** Export stems (each track as individual WAV file)

**User Actions:**
1. Select track 1 → File → Export → Save as `track-1.wav`
2. Select track 2 → File → Export → Save as `track-2.wav`
3. (Repeat for all tracks)

**Agent Observes Pattern:**
- Action sequence: Select track → Export → Increment filename
- Suggests: "Create macro: Export all tracks as stems?"

**User Approves:**
- Agent generates batch script
- One-click execution: Exports all tracks in 10 seconds

### Input/Output Specification

**Inputs:**
```json
{
  "actionLog": [
    {"timestamp": 1.234, "action": "select_track", "trackId": "track-1"},
    {"timestamp": 1.456, "action": "export_audio", "format": "wav"},
    {"timestamp": 2.123, "action": "select_track", "trackId": "track-2"}
  ],
  "userPreferences": {
    "autoSuggest": true,
    "minRepetitions": 3
  }
}
```

**Outputs:**
```json
{
  "detectedPattern": {
    "type": "batch_export",
    "confidence": 0.92,
    "description": "Export each track as individual WAV file"
  },
  "suggestedMacro": {
    "name": "Export Stems",
    "script": "function export_stems() ... end"
  }
}
```

---

## 6. Plugin Optimization Agent

### Core Responsibilities
1. **CPU Load Balancing**
   - Monitor per-plugin CPU usage in real-time
   - Identify processing bottlenecks
   - Suggest track freezing or plugin replacement

2. **Latency Optimization**
   - Measure plugin latency (PDC)
   - Suggest low-latency alternatives
   - Recommend track recording monitoring mode (input vs. auto)

3. **Unused Plugin Detection**
   - Identify bypassed or inactive plugins
   - Suggest removal to free CPU
   - Alert when plugin settings are at default (unused)

4. **Freeze/Commit Recommendations**
   - Analyze which tracks consume most CPU
   - Suggest freezing (render to audio, keep plugin chain)
   - Commit option (permanent render, remove plugins)

### Real-Time Monitoring

```
┌─────────────────────────────────────────────────────────────┐
│           Plugin Performance Dashboard                       │
├─────────────────────────────────────────────────────────────┤
│  CPU Usage: 68% (High)         Buffer: 512 samples          │
│                                                              │
│  Top CPU Consumers:                                          │
│  1. Track 3 - Reverb XL        24%  [Suggest Freeze]        │
│  2. Track 5 - Synth Stack      18%  [OK]                     │
│  3. Track 1 - Vocal Chain      12%  [OK]                     │
│                                                              │
│  Recommendations:                                            │
│  • Freeze Track 3 to free 24% CPU                            │
│  • Replace Reverb XL with Reverb Lite (same sound, 60% CPU) │
│                                                              │
│  [Apply Suggestions] [Dismiss]                               │
└─────────────────────────────────────────────────────────────┘
```

### Input/Output Specification

**Inputs:**
```json
{
  "systemMetrics": {
    "cpuUsage": 68.0,
    "bufferSize": 512,
    "sampleRate": 48000,
    "dropouts": 2
  },
  "pluginMetrics": [
    {
      "trackId": "track-3",
      "pluginName": "Reverb XL",
      "cpuUsage": 24.0,
      "latency": 2048,
      "bypass": false
    }
  ]
}
```

**Outputs:**
```json
{
  "optimizations": [
    {
      "type": "freeze_track",
      "trackId": "track-3",
      "cpuSavings": 24.0,
      "priority": "high"
    },
    {
      "type": "replace_plugin",
      "trackId": "track-3",
      "currentPlugin": "Reverb XL",
      "suggestedPlugin": "Reverb Lite",
      "cpuSavings": 14.4,
      "soundQuality": "equivalent"
    }
  ]
}
```

### Plugin Database

The agent maintains a database of plugin characteristics:

| Plugin | CPU (%) | Latency (samples) | Quality | Alternatives |
|--------|---------|-------------------|---------|--------------|
| Reverb XL | 24 | 2048 | Excellent | Reverb Lite (10%, 512) |
| EQ Pro | 8 | 0 | Excellent | EQ Basic (3%, 0) |
| Compressor Ultra | 15 | 256 | Excellent | Compressor Standard (7%, 64) |

**Learning:**
- Agent learns from user decisions (when they accept/reject suggestions)
- Updates quality ratings based on user preferences
- Builds personalized optimization strategies

---

## Agent Interaction Examples

### Example 1: Vocal Comping Workflow

```
User Records 5 Vocal Takes
  ↓
Editing Agent: Analyzes all takes, rates each section
  ↓
Agent Suggests: "Best comp from Take 3 (verse), Take 5 (chorus)"
  ↓
User Accepts → Agent auto-crossfades between selections
  ↓
Mixing Agent: "Vocal comp sounds compressed, suggest light EQ?"
  ↓
User Reviews → Applies suggested EQ
  ↓
Knowledge DB: Stores successful comp + mixing pattern
```

### Example 2: Compliance Check Workflow

```
User Finishes Mix
  ↓
Compliance Agent: "Running EBU R128 validation..."
  ↓
Agent Detects: "True-peak exceeds -1 dBTP at 03:45"
  ↓
Agent Suggests: "Apply limiter with -0.5 dB ceiling?"
  ↓
User Accepts → Plugin Optimization Agent: "Limiter adds 10% CPU, freeze reverb track?"
  ↓
User Freezes Track → Compliance Agent: "Re-checking... PASS"
  ↓
Agent Generates PDF Report → User Signs & Exports
```

### Example 3: Room Calibration Workflow

```
User: "Calibrate monitoring system"
  ↓
Room Calibration Agent: "Place mic at listening position"
  ↓
Agent Plays Sine Sweep → Captures Response
  ↓
Agent Analyzes: "Left speaker -3 dB @ 80 Hz, +2 dB @ 8 kHz"
  ↓
Agent Generates EQ Correction → Applies to Monitoring Chain
  ↓
Agent Verifies: "Frequency response now ±1.5 dB 40 Hz – 16 kHz"
  ↓
Knowledge DB: Stores calibration profile "Studio A - Position 1"
  ↓
Mixing Agent: Uses room data to adjust mix decisions (less bass boost needed)
```

---

## Agent Development SDK

### Creating Custom Agents

**Python Agent Template:**
```python
from soundpro_sdk import Agent, MessageBus, KnowledgeDB

class MyCustomAgent(Agent):
    def __init__(self, message_bus: MessageBus, knowledge_db: KnowledgeDB):
        super().__init__("my-custom-agent")
        self.bus = message_bus
        self.db = knowledge_db

        # Subscribe to relevant events
        self.bus.subscribe("session.track.added", self.on_track_added)
        self.bus.subscribe("session.playback.started", self.on_playback)

    def on_track_added(self, event):
        track_id = event['trackId']
        # Custom logic: analyze track, make suggestions
        self.bus.publish("agent.suggestion", {
            "agentId": self.id,
            "message": f"Track {track_id} added"
        })

    def on_playback(self, event):
        # Monitor playback in real-time
        audio_buffer = event['audioBuffer']
        # Process audio...
        pass

    def analyze(self, data):
        # Store results in knowledge DB
        self.db.store(f"agent.{self.id}.results", data)
```

**Agent Registration:**
```json
{
  "agentId": "com.company.my-custom-agent",
  "version": "1.0.0",
  "name": "My Custom Agent",
  "description": "Does something useful",
  "events": [
    "session.track.added",
    "session.playback.started"
  ],
  "permissions": ["read_audio", "write_suggestions"]
}
```

---

## Summary

The six-agent architecture provides:

1. **Modularity:** Each agent is independently developed/tested
2. **Scalability:** Add new agents without modifying core system
3. **Intelligence:** Agents learn from user behavior and share knowledge
4. **Transparency:** All agent actions logged and auditable
5. **Extensibility:** SDK enables third-party agent development

**Agent Coordination Principles:**
- Agents never block real-time audio processing
- Suggestions are non-intrusive (user maintains creative control)
- Agents collaborate (e.g., mixing agent uses calibration data)
- Continuous learning (improve recommendations over time)

**Next Steps:**
1. Implement message bus (pub/sub with priority queue)
2. Build knowledge DB schema (SQLite + vector embeddings)
3. Develop pilot agent (Editing Agent for transient detection)
4. Create agent development SDK documentation
5. Recruit beta testers to train agent models

---

**END OF AGENT SUBSYSTEMS DOCUMENTATION**
