# Data Structures & File Architecture

## Overview

SoundPro uses a hybrid file format combining JSON (human-readable metadata) with binary blobs (efficient audio/state storage). This architecture enables version control, debugging, and high-performance I/O.

---

## 1. Session File Format (`.spro`)

### File Structure

```
┌─────────────────────────────────────────────────────────────┐
│                    .spro File Layout                         │
├─────────────────────────────────────────────────────────────┤
│  [Header]                  8 bytes                           │
│    Magic: "SPRO"           4 bytes                           │
│    Version: 0x01000000     4 bytes (1.0.0.0)                 │
├─────────────────────────────────────────────────────────────┤
│  [JSON Metadata Block]     Variable size                     │
│    Session metadata                                          │
│    Track definitions                                         │
│    Routing graph                                             │
│    Automation data                                           │
│    Plugin state (text-based parameters)                      │
│    Agent data                                                │
├─────────────────────────────────────────────────────────────┤
│  [Binary Section Offset Table]                               │
│    Offset to waveform cache     8 bytes                      │
│    Offset to undo history       8 bytes                      │
│    Offset to plugin blobs       8 bytes                      │
│    Offset to audio cache        8 bytes (optional)           │
├─────────────────────────────────────────────────────────────┤
│  [Waveform Cache]          Compressed PNG thumbnails         │
│  [Undo History]            Compressed state snapshots        │
│  [Plugin Binary Blobs]     Vendor-specific plugin state      │
│  [Audio Cache]             Embedded audio files (optional)   │
└─────────────────────────────────────────────────────────────┘
```

### JSON Metadata Schema

```json
{
  "$schema": "https://soundpro.io/schemas/session-v1.json",
  "version": "1.0.0",
  "metadata": {
    "title": "Epic Song Mix",
    "artist": "Artist Name",
    "composer": "Composer Name",
    "engineer": "Engineer Name",
    "studio": "Studio Name",
    "date": {
      "created": "2025-12-05T10:00:00Z",
      "modified": "2025-12-05T15:30:00Z",
      "lastPlayed": "2025-12-05T14:20:00Z"
    },
    "audio": {
      "sampleRate": 48000,
      "bitDepth": 24,
      "frameDuration": 512
    },
    "musical": {
      "tempo": 120.0,
      "timeSignature": {
        "numerator": 4,
        "denominator": 4
      },
      "key": "C major"
    },
    "compliance": {
      "targets": ["THX", "AVIXA-CTS", "EBU-R128"],
      "status": "pending | passed | failed",
      "lastCheck": "2025-12-05T16:00:00Z"
    },
    "guid": "550e8400-e29b-41d4-a716-446655440000"
  },

  "tracks": [ /* See Track Object below */ ],
  "master": { /* Master track object */ },
  "routing": { /* See Routing Graph below */ },
  "automation": { /* See Automation Data below */ },
  "markers": [ /* See Markers below */ ],
  "audioFiles": { /* See Audio File Registry below */ },
  "pluginState": { /* See Plugin State below */ },
  "agentData": { /* See Agent Data below */ }
}
```

---

## 2. Track Object Schema

### Base Track Definition

```json
{
  "id": "track-uuid-1234",
  "name": "Lead Vocal",
  "type": "audio",  // audio, midi, aux, master, vca, folder
  "order": 0,
  "color": {
    "hex": "#FF5733",
    "name": "Red"
  },
  "icon": "microphone",  // Predefined icon set

  "io": {
    "input": {
      "source": "Interface:Input-1",
      "type": "mono | stereo | surround",
      "gain": 0.0  // dB
    },
    "output": {
      "destination": "master",
      "type": "stereo"
    }
  },

  "clips": [ /* Array of Clip objects */ ],

  "dspChain": {
    "inserts": [ /* Array of Plugin Slot objects */ ],
    "sends": [ /* Array of Send objects */ ]
  },

  "mixer": {
    "fader": 0.0,        // dB, -∞ to +12
    "pan": 0.0,          // -100 (L) to +100 (R)
    "mute": false,
    "solo": false,
    "phase": false,      // Phase invert
    "width": 100,        // Stereo width %
    "monitoring": "auto" // auto, input, off
  },

  "automation": {
    "volume": [ /* Automation point array */ ],
    "pan": [],
    "mute": [],
    "pluginParams": {}
  },

  "grouping": {
    "editGroup": "vocals",
    "mixGroup": "vocals",
    "vcaMaster": "vca-1",
    "folder": "folder-uuid"
  },

  "freeze": {
    "status": "unfrozen",  // unfrozen, frozen, committed
    "cachedAudio": "path/to/frozen/audio.wav",
    "frozenChain": [ /* Snapshot of plugin chain */ ]
  },

  "metadata": {
    "recordDate": "2025-12-05T12:30:00Z",
    "takeNumber": 3,
    "notes": "Best take, slight pitch correction needed",
    "tags": ["vocal", "lead", "verse-1"]
  }
}
```

### Track Type Variations

**MIDI Track:**
```json
{
  "type": "midi",
  "io": {
    "input": {
      "source": "USB-MIDI-Controller",
      "channel": 1
    },
    "output": {
      "destination": "VST-Synth",
      "channel": 1
    }
  },
  "instrument": {
    "plugin": "com.company.synth",
    "preset": "Warm Pad"
  },
  "clips": [ /* MIDI Clip objects */ ]
}
```

**VCA Track:**
```json
{
  "type": "vca",
  "controlledTracks": ["track-1", "track-2", "track-3"],
  "mixer": {
    "fader": 0.0,  // Controls grouped tracks
    "mute": false
  }
}
```

---

## 3. Clip Object Schema

### Audio Clip

```json
{
  "id": "clip-uuid-5678",
  "name": "Lead Vocal Take 3",
  "type": "audio",

  "sourceFile": {
    "path": "audio-files/lead-vocal-03.wav",
    "guid": "audio-file-guid-9999"
  },

  "timeline": {
    "startTime": 10.5,      // seconds (absolute timeline position)
    "duration": 45.2,       // seconds (visible clip duration)
    "playlistLane": 0,      // Playlist lane index (0 = main)
    "locked": false         // Prevent accidental movement
  },

  "region": {
    "sourceStart": 2.0,     // Trim point in source file (seconds)
    "sourceEnd": 47.2,      // Trim point in source file (seconds)
    "snapToGrid": true,
    "looped": false,
    "loopCount": 1
  },

  "processing": {
    "gain": 0.0,            // Clip gain (dB)
    "normalize": false,
    "reverse": false,

    "fadeIn": {
      "enabled": true,
      "duration": 0.5,      // seconds
      "curve": "equal-power" // linear, equal-power, exponential, s-curve
    },
    "fadeOut": {
      "enabled": true,
      "duration": 1.0,
      "curve": "linear"
    },
    "crossfade": {
      "enabled": true,
      "duration": 0.25,
      "curve": "equal-power"
    },

    "timeStretch": {
      "enabled": false,
      "ratio": 1.0,         // 0.5 = half speed, 2.0 = double speed
      "algorithm": "elastique-pro" // elastique-pro, wsola, phase-vocoder
    },
    "pitchShift": {
      "enabled": false,
      "semitones": 0.0,
      "preserveFormants": true
    }
  },

  "analysis": {
    "transients": [10.5, 11.2, 11.8, 12.5],  // Detected transient times
    "beats": [10.0, 10.5, 11.0, 11.5],       // Detected beats
    "loudness": {
      "integrated": -18.5,  // LUFS
      "range": 6.2,         // LU
      "peak": -3.2,         // dBFS
      "truePeak": -2.8      // dBTP
    },
    "spectral": {
      "centroid": 2500.0,   // Hz (brightness)
      "rolloff": 8000.0,    // Hz (high-frequency content)
      "flatness": 0.3       // 0-1 (noise vs. tonal)
    }
  },

  "metadata": {
    "color": "#00FF00",
    "notes": "Great energy, slight timing correction needed",
    "tags": ["keeper", "verse"],
    "rating": 5           // 1-5 stars
  }
}
```

### MIDI Clip

```json
{
  "id": "clip-midi-1234",
  "name": "Piano Melody",
  "type": "midi",

  "timeline": {
    "startTime": 0.0,
    "duration": 16.0,
    "playlistLane": 0
  },

  "midiData": {
    "notes": [
      {
        "pitch": 60,        // C4 (MIDI note number)
        "velocity": 80,     // 0-127
        "startTime": 0.0,   // beats (relative to clip start)
        "duration": 1.0     // beats
      },
      {
        "pitch": 64,        // E4
        "velocity": 85,
        "startTime": 1.0,
        "duration": 1.0
      }
    ],
    "controlChanges": [
      {
        "controller": 1,    // Modulation wheel
        "value": 64,        // 0-127
        "time": 2.0         // beats
      }
    ],
    "programChanges": [],
    "pitchBend": []
  },

  "quantization": {
    "enabled": false,
    "grid": "1/16",         // 1/4, 1/8, 1/16, 1/32
    "strength": 100,        // 0-100%
    "swing": 0              // 0-100%
  }
}
```

---

## 4. DSP Chain & Plugin State

### DSP Chain Structure

```json
{
  "trackId": "track-uuid-1234",
  "inserts": [
    {
      "slot": 0,
      "enabled": true,
      "plugin": {
        "type": "internal",  // internal, aax, vst3, au, clap
        "id": "com.soundpro.eq.parametric",
        "name": "Parametric EQ",
        "vendor": "SoundPro",
        "version": "1.0.0",
        "guid": "plugin-guid-0001",

        "io": {
          "inputs": 2,
          "outputs": 2,
          "sidechain": false
        },

        "latency": 0,         // samples
        "bypass": false,

        "parameters": {
          "band1_freq": 100.0,
          "band1_gain": -2.5,
          "band1_q": 1.5,
          "band1_type": "bell",
          "band2_freq": 8000.0,
          "band2_gain": +2.0,
          "band2_q": 0.7,
          "band2_type": "shelf"
        },

        "preset": "Vocal Clarity",

        "binaryState": {
          "offset": 12345,    // Offset in binary section
          "size": 2048        // Bytes
        }
      }
    },
    {
      "slot": 1,
      "enabled": true,
      "plugin": {
        "type": "vst3",
        "id": "com.fabfilter.pro-q3",
        "name": "FabFilter Pro-Q 3",
        "vendor": "FabFilter",
        "version": "3.2.1",
        "guid": "plugin-guid-0002",

        "io": {
          "inputs": 2,
          "outputs": 2,
          "sidechain": true
        },

        "latency": 64,
        "bypass": false,

        "parameters": {},    // Vendor-specific format

        "binaryState": {
          "offset": 14393,
          "size": 8192
        }
      }
    }
  ],

  "sends": [
    {
      "slot": 0,
      "destination": "aux-1",
      "level": -12.0,        // dB
      "pan": 0.0,            // -100 to +100
      "preFader": false,
      "mute": false
    },
    {
      "slot": 1,
      "destination": "aux-2",
      "level": -18.0,
      "pan": 0.0,
      "preFader": true,
      "mute": false
    }
  ],

  "totalLatency": 64,        // Sum of all plugin latencies
  "pdcCompensation": 64      // Delay compensation applied
}
```

### Plugin State Versioning

**Problem:** Plugin updates may break saved sessions.

**Solution:** Store plugin version + fallback parameters.

```json
{
  "plugin": {
    "id": "com.company.compressor",
    "version": "2.0.0",
    "fallbackVersions": ["1.9.0", "1.5.0"],

    "parameters": {
      "threshold": -18.0,
      "ratio": 4.0,
      "attack": 10.0,
      "release": 100.0
    },

    "compatibilityMode": {
      "enabled": false,
      "targetVersion": "1.9.0"
    }
  }
}
```

**Session Load Behavior:**
- If exact version found → Load native state
- If compatible version found → Load with conversion
- If no version found → Load fallback parameters (basic controls)
- Alert user: "Plugin version mismatch, results may differ"

---

## 5. Routing Graph

### Bus/Aux Routing

```json
{
  "buses": [
    {
      "id": "aux-1",
      "name": "Reverb Bus",
      "type": "stereo",

      "inputs": [
        {"source": "track-1", "level": -12.0},
        {"source": "track-2", "level": -15.0}
      ],

      "dspChain": {
        "inserts": [
          {
            "slot": 0,
            "plugin": {
              "id": "com.valhalla.vintage-verb",
              "name": "Valhalla VintageVerb"
            }
          }
        ]
      },

      "output": {
        "destination": "master",
        "level": 0.0
      },

      "mixer": {
        "fader": 0.0,
        "pan": 0.0,
        "mute": false,
        "solo": false
      }
    }
  ],

  "master": {
    "id": "master",
    "name": "Master",
    "type": "stereo",

    "dspChain": {
      "inserts": [
        {
          "slot": 0,
          "plugin": {
            "id": "com.soundpro.limiter",
            "name": "True Peak Limiter",
            "parameters": {
              "ceiling": -1.0,  // dBTP
              "release": 100.0  // ms
            }
          }
        }
      ]
    },

    "output": {
      "destination": "Interface:Output-1-2",
      "level": 0.0
    },

    "mixer": {
      "fader": 0.0,
      "mute": false
    }
  }
}
```

### Sidechain Routing

```json
{
  "trackId": "track-bass",
  "dspChain": {
    "inserts": [
      {
        "slot": 0,
        "plugin": {
          "id": "com.company.compressor",
          "name": "Sidechain Compressor",
          "parameters": {
            "threshold": -20.0,
            "ratio": 8.0,
            "sidechainEnabled": true
          }
        },
        "sidechain": {
          "source": "track-kick",
          "filter": {
            "enabled": true,
            "type": "highpass",
            "freq": 100.0
          }
        }
      }
    ]
  }
}
```

---

## 6. Automation Data

### Automation Point Structure

```json
{
  "trackId": "track-uuid-1234",
  "automation": {
    "volume": {
      "enabled": true,
      "mode": "read",  // off, read, write, touch, latch
      "points": [
        {"time": 0.0, "value": -6.0, "curve": "linear"},
        {"time": 10.0, "value": 0.0, "curve": "exponential"},
        {"time": 20.0, "value": -12.0, "curve": "s-curve"}
      ]
    },

    "pan": {
      "enabled": true,
      "mode": "read",
      "points": [
        {"time": 0.0, "value": -50.0},
        {"time": 5.0, "value": +50.0}
      ]
    },

    "mute": {
      "enabled": true,
      "mode": "read",
      "points": [
        {"time": 0.0, "value": false},
        {"time": 10.0, "value": true},
        {"time": 20.0, "value": false}
      ]
    },

    "pluginParams": {
      "com.company.eq:slot-0": {
        "band1_freq": {
          "enabled": true,
          "mode": "read",
          "points": [
            {"time": 0.0, "value": 1000.0},
            {"time": 10.0, "value": 2000.0}
          ]
        }
      }
    }
  }
}
```

### Automation Curves

| Curve Type | Description | Formula |
|------------|-------------|---------|
| **Linear** | Straight line | `y = mx + b` |
| **Exponential** | Smooth acceleration | `y = a * e^(bx)` |
| **Logarithmic** | Smooth deceleration | `y = a * log(bx)` |
| **S-Curve** | Slow start/end, fast middle | `y = 1 / (1 + e^(-k(x-x0)))` |
| **Bezier** | Custom curve (user-defined control points) | Cubic Bezier equation |

---

## 7. Markers & Regions

### Marker Types

```json
{
  "markers": [
    {
      "id": "marker-1",
      "name": "Verse 1",
      "type": "marker",      // marker, region, tempo-change
      "time": 10.0,          // seconds
      "color": "#FF5733",
      "comments": "Start of first verse"
    },
    {
      "id": "region-1",
      "name": "Chorus",
      "type": "region",
      "startTime": 30.0,
      "endTime": 50.0,
      "color": "#00FF00"
    },
    {
      "id": "tempo-1",
      "name": "Tempo Change",
      "type": "tempo-change",
      "time": 60.0,
      "tempo": 140.0,        // New tempo
      "timeSignature": {
        "numerator": 3,
        "denominator": 4
      }
    }
  ]
}
```

---

## 8. Audio File Registry

### Referenced Audio Files

**Problem:** Audio files may be moved, renamed, or deleted.

**Solution:** Store multiple identifiers + checksum for relinking.

```json
{
  "audioFiles": {
    "audio-file-guid-9999": {
      "guid": "audio-file-guid-9999",
      "originalPath": "/Users/studio/recordings/lead-vocal-03.wav",
      "currentPath": "/Users/studio/recordings/lead-vocal-03.wav",
      "filename": "lead-vocal-03.wav",

      "metadata": {
        "sampleRate": 48000,
        "bitDepth": 24,
        "channels": 1,
        "duration": 180.5,    // seconds
        "fileSize": 25920000, // bytes
        "format": "WAV"
      },

      "checksum": {
        "algorithm": "SHA-256",
        "hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      },

      "peaks": {
        "resolution": 1024,   // Samples per peak
        "data": [0.1, 0.3, 0.5, 0.4, 0.2, ...]  // Peak values (0-1)
      },

      "status": "online",     // online, offline, missing
      "lastVerified": "2025-12-05T15:30:00Z"
    }
  }
}
```

### Audio File Relinking Algorithm

```
On Session Load:
  For each audio file:
    1. Check if currentPath exists → ONLINE
    2. If not, check originalPath → ONLINE, update currentPath
    3. If not, search by filename in project directory → ONLINE, update currentPath
    4. If not, search by checksum in project directory → ONLINE, update currentPath
    5. If not → OFFLINE, prompt user to locate
```

---

## 9. Agent Data Storage

### Agent Knowledge Database

```json
{
  "agentData": {
    "editing": {
      "learnedPatterns": [
        {
          "pattern": "vocal-comp",
          "confidence": 0.92,
          "description": "User prefers tight vocal comps with 50ms crossfades",
          "usageCount": 15
        }
      ],
      "transientSensitivity": 0.75,
      "quantizeStrength": 0.5
    },

    "mixing": {
      "mixingStyle": "radio-ready",
      "favoritePlugins": [
        "com.fabfilter.pro-q3",
        "com.valhalla.vintage-verb"
      ],
      "eqPreferences": {
        "vocals": [
          {"freq": 400, "gain": -3.0, "q": 1.5},
          {"freq": 8000, "gain": +2.0, "q": 0.7}
        ]
      }
    },

    "calibration": {
      "profiles": [
        {
          "name": "Studio A - Position 1",
          "date": "2025-12-05",
          "speakers": [ /* Calibration data */ ]
        }
      ],
      "activeProfile": "Studio A - Position 1"
    },

    "compliance": {
      "defaultStandard": "EBU-R128",
      "alertThreshold": 0.5,  // dB margin before alert
      "history": [
        {
          "sessionId": "session-guid",
          "date": "2025-12-05",
          "standard": "EBU-R128",
          "result": "passed",
          "score": 98
        }
      ]
    },

    "workflow": {
      "macros": [
        {
          "name": "Export Stems",
          "script": "function export_stems() ... end",
          "hotkey": "Cmd+Shift+E"
        }
      ],
      "recentActions": [
        {"action": "normalize_tracks", "timestamp": "2025-12-05T14:00:00Z"}
      ]
    },

    "pluginOptimization": {
      "cpuThreshold": 75.0,  // % CPU before warnings
      "autoFreeze": false,
      "pluginBlacklist": [
        "com.buggy.plugin"  // Known problematic plugins
      ]
    }
  }
}
```

---

## 10. Compliance Metadata Block

### Certification Data

```json
{
  "compliance": {
    "sessionId": "session-guid",
    "standard": "THX-Certified-Studio",
    "version": "1.0",

    "measurements": {
      "loudness": {
        "integrated": -23.0,  // LUFS
        "range": 8.5,         // LU
        "truePeak": -1.0,     // dBTP
        "shortTerm": -20.0,   // LUFS (max)
        "momentary": -18.0,   // LUFS (max)
        "timestamp": "2025-12-05T16:00:00Z"
      },

      "roomAcoustics": {
        "rt60": {
          "125Hz": 0.45,
          "250Hz": 0.42,
          "500Hz": 0.38,
          "1kHz": 0.35,
          "2kHz": 0.33,
          "4kHz": 0.32,
          "8kHz": 0.30
        },

        "noiseFloor": {
          "level": 28,        // dB SPL
          "curve": "NC-28",
          "measurement": "A-weighted"
        },

        "calibration": {
          "referenceLevel": 85,  // dB SPL @ -20 dBFS
          "standard": "THX",
          "date": "2025-12-05",
          "eqCurve": [
            {"freq": 31.5, "gain": 0.0},
            {"freq": 63, "gain": +1.0},
            {"freq": 125, "gain": +2.0}
          ]
        },

        "sti": {
          "value": 0.72,
          "rating": "Good"  // Excellent, Good, Fair, Poor, Bad
        }
      },

      "dynamicRange": {
        "drMeter": 12,        // DR units (EBU Tech 3342)
        "crestFactor": 15.0   // dB
      },

      "spectralBalance": {
        "bassEnergy": 0.35,   // 20-200 Hz (0-1)
        "midEnergy": 0.45,    // 200-5000 Hz
        "highEnergy": 0.20    // 5000-20000 Hz
      }
    },

    "validation": {
      "passed": true,
      "score": 95,          // 0-100

      "violations": [
        {
          "timestamp": "00:03:45",
          "metric": "truePeak",
          "measured": -0.8,
          "threshold": -1.0,
          "severity": "critical",  // critical, warning, info
          "message": "True-peak exceeds -1 dBTP threshold"
        }
      ],

      "warnings": [
        {
          "metric": "rt60-500Hz",
          "measured": 0.42,
          "target": 0.38,
          "severity": "warning",
          "message": "RT60 slightly elevated at 500 Hz"
        }
      ]
    },

    "certification": {
      "certifiedBy": "John Doe, CTS-D",
      "organization": "Studio Name",
      "date": "2025-12-05",
      "signature": "digital-signature-hash",
      "certificate": {
        "number": "THX-2025-12345",
        "expirationDate": "2026-12-05"
      }
    },

    "exportMetadata": {
      "format": "PDF",
      "path": "compliance-reports/report-2025-12-05.pdf",
      "checksum": "sha256-hash"
    }
  }
}
```

---

## 11. Undo/Redo Stack

### State Snapshot Structure

**Problem:** Full session snapshots are expensive (100+ MB).

**Solution:** Delta compression (store only changes).

```json
{
  "undoStack": [
    {
      "id": "undo-1",
      "timestamp": "2025-12-05T14:10:00Z",
      "description": "Move clip on track 1",
      "type": "delta",  // delta, full-snapshot

      "delta": {
        "trackId": "track-1",
        "clipId": "clip-5678",
        "changes": {
          "timeline.startTime": {
            "old": 10.0,
            "new": 12.0
          }
        }
      }
    },
    {
      "id": "undo-2",
      "timestamp": "2025-12-05T14:15:00Z",
      "description": "Apply EQ to track 2",
      "type": "delta",

      "delta": {
        "trackId": "track-2",
        "dspChain.inserts.slot-0": {
          "old": null,
          "new": { /* Plugin object */ }
        }
      }
    },
    {
      "id": "undo-10",
      "timestamp": "2025-12-05T14:30:00Z",
      "description": "Full snapshot checkpoint",
      "type": "full-snapshot",

      "snapshot": {
        "offset": 98765,  // Offset in binary section
        "size": 102400,   // Bytes (compressed)
        "compression": "zstd"
      }
    }
  ],

  "redoStack": [ /* Same structure */ ],

  "config": {
    "maxUndoSteps": 1000,
    "snapshotInterval": 10,  // Full snapshot every N steps
    "persistToDisk": true
  }
}
```

---

## 12. Session Export Formats

### Export Presets

```json
{
  "exportPresets": [
    {
      "name": "WAV Stereo 24-bit",
      "format": "wav",
      "sampleRate": 48000,
      "bitDepth": 24,
      "channels": 2,
      "dither": "TPDF",
      "normalization": {
        "enabled": true,
        "target": -1.0,      // dBTP
        "type": "true-peak"
      }
    },
    {
      "name": "MP3 320 kbps",
      "format": "mp3",
      "sampleRate": 44100,
      "bitrate": 320,
      "channels": 2,
      "quality": "highest"
    },
    {
      "name": "Dolby Atmos ADM",
      "format": "wav",
      "sampleRate": 48000,
      "bitDepth": 24,
      "channels": "7.1.4",
      "metadata": {
        "format": "ADM",     // Audio Definition Model
        "renderer": "dolby-atmos"
      }
    }
  ]
}
```

---

## 13. File Format Versioning & Migration

### Version Compatibility

| Version | Changes | Migration Required |
|---------|---------|-------------------|
| **1.0.0** | Initial release | N/A |
| **1.1.0** | Added agent data section | Auto-migrate (add empty section) |
| **1.2.0** | Changed automation curve format | Manual review recommended |
| **2.0.0** | Breaking: New routing graph structure | Full migration required |

### Migration Script Example

```python
def migrate_session_1_0_to_1_1(session_data):
    """Migrate session from v1.0 to v1.1"""

    # Add agent data section if missing
    if "agentData" not in session_data:
        session_data["agentData"] = {
            "editing": {},
            "mixing": {},
            "calibration": {},
            "compliance": {},
            "workflow": {},
            "pluginOptimization": {}
        }

    # Update version
    session_data["version"] = "1.1.0"

    return session_data
```

---

## 14. Performance Optimizations

### Lazy Loading

**Problem:** Large sessions (100+ tracks) slow to load.

**Solution:** Load metadata first, audio files on-demand.

```json
{
  "loadingStrategy": {
    "metadata": "immediate",       // Load on session open
    "waveformCache": "immediate",  // Load thumbnails
    "audioFiles": "lazy",          // Load when track is visible
    "pluginState": "lazy",         // Load when plugin is opened
    "undoHistory": "lazy"          // Load on first undo
  }
}
```

### Binary Section Compression

| Data Type | Compression | Ratio |
|-----------|-------------|-------|
| Waveform cache (PNG) | Built-in | 10:1 |
| Undo history | Zstandard | 5:1 |
| Plugin blobs | None (pre-compressed) | 1:1 |
| Audio cache (optional) | FLAC | 2:1 |

---

## Summary

SoundPro's data architecture provides:

1. **Human-readable metadata** (JSON for debugging, version control)
2. **Efficient binary storage** (waveforms, plugin state, undo history)
3. **Version migration** (forward/backward compatibility)
4. **Robust file handling** (checksums, relinking, crash recovery)
5. **Scalability** (lazy loading, compression, delta undo)

**Design Principles:**
- **Separation of concerns:** Metadata vs. binary data
- **Extensibility:** Easy to add new fields without breaking old sessions
- **Reliability:** Checksums, digital signatures, audit trails
- **Performance:** Lazy loading, compression, efficient I/O

**Next Steps:**
1. Implement session serializer/deserializer (C++/Rust)
2. Build migration tool for version upgrades
3. Develop audio file relinking algorithm
4. Create session validation tool (check integrity)
5. Write unit tests for all data structures

---

**END OF DATA STRUCTURES DOCUMENTATION**
