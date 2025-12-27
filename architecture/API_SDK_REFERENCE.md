# API & SDK Reference

## Overview

SoundPro provides comprehensive APIs for plugin developers, hardware manufacturers, AI/ML researchers, and automation scripters. All APIs prioritize real-time safety, thread-safety, and cross-platform compatibility.

---

## 1. Plugin Development API

### 1.1 Core Plugin Interface

**Language:** C++ (C ABI for compatibility)

```cpp
// soundpro_plugin_api.h

#ifndef SOUNDPRO_PLUGIN_API_H
#define SOUNDPRO_PLUGIN_API_H

#include <stdint.h>
#include <stddef.h>

#ifdef __cplusplus
extern "C" {
#endif

// Version
#define SOUNDPRO_API_VERSION_MAJOR 1
#define SOUNDPRO_API_VERSION_MINOR 0
#define SOUNDPRO_API_VERSION_PATCH 0

// Plugin Types
typedef enum {
    PLUGIN_TYPE_EFFECT,
    PLUGIN_TYPE_INSTRUMENT,
    PLUGIN_TYPE_ANALYZER,
    PLUGIN_TYPE_UTILITY
} PluginType;

// Parameter Types
typedef enum {
    PARAM_TYPE_FLOAT,
    PARAM_TYPE_INT,
    PARAM_TYPE_BOOL,
    PARAM_TYPE_STRING,
    PARAM_TYPE_CHOICE
} ParameterType;

// Audio Format
typedef struct {
    uint32_t sampleRate;
    uint32_t bufferSize;
    uint8_t numInputs;
    uint8_t numOutputs;
} AudioFormat;

// Parameter Definition
typedef struct {
    uint32_t id;
    const char* name;
    const char* label;         // Display name
    ParameterType type;
    double minValue;
    double maxValue;
    double defaultValue;
    double stepSize;
    const char** choices;      // For PARAM_TYPE_CHOICE
    uint32_t numChoices;
} ParameterInfo;

// Plugin Descriptor
typedef struct {
    const char* id;            // Unique ID (com.company.plugin-name)
    const char* name;
    const char* vendor;
    const char* version;
    PluginType type;

    uint8_t numInputs;
    uint8_t numOutputs;
    bool supportsSidechain;
    bool supportsMultiMono;

    uint32_t numParameters;
    const ParameterInfo* parameters;

    uint32_t latency;          // Fixed latency in samples (0 = zero-latency)
} PluginDescriptor;

// Host Callbacks
typedef struct {
    // Time information
    double (*getPlayheadPosition)(void* hostContext);
    double (*getTempo)(void* hostContext);
    void (*getTimeSignature)(void* hostContext, int* numerator, int* denominator);

    // MIDI
    void (*sendMIDI)(void* hostContext, const uint8_t* data, size_t size);

    // Parameter automation
    void (*beginParameterChange)(void* hostContext, uint32_t paramId);
    void (*setParameterValue)(void* hostContext, uint32_t paramId, double value);
    void (*endParameterChange)(void* hostContext, uint32_t paramId);

    // Latency reporting
    void (*reportLatencyChange)(void* hostContext, uint32_t newLatency);

    // GUI
    void (*requestResize)(void* hostContext, uint32_t width, uint32_t height);
} HostCallbacks;

// Plugin Instance
typedef struct SoundProPlugin SoundProPlugin;

// Plugin API Functions
typedef struct {
    // Lifecycle
    SoundProPlugin* (*create)(const HostCallbacks* callbacks, void* hostContext);
    void (*destroy)(SoundProPlugin* plugin);

    // Descriptor
    const PluginDescriptor* (*getDescriptor)();

    // Audio setup
    bool (*initialize)(SoundProPlugin* plugin, const AudioFormat* format);
    void (*shutdown)(SoundProPlugin* plugin);
    void (*reset)(SoundProPlugin* plugin);  // Clear buffers, reset state

    // Processing
    void (*processAudio)(
        SoundProPlugin* plugin,
        const float** inputs,
        float** outputs,
        uint32_t numSamples
    );

    void (*processSidechain)(
        SoundProPlugin* plugin,
        const float** sidechainInputs,
        uint32_t numSamples
    );

    // Parameters
    void (*setParameter)(SoundProPlugin* plugin, uint32_t id, double value);
    double (*getParameter)(SoundProPlugin* plugin, uint32_t id);
    const char* (*getParameterText)(SoundProPlugin* plugin, uint32_t id);

    // State management
    size_t (*getStateSize)(SoundProPlugin* plugin);
    void (*getState)(SoundProPlugin* plugin, void* buffer, size_t size);
    void (*setState)(SoundProPlugin* plugin, const void* buffer, size_t size);

    // GUI (optional)
    void (*createGUI)(SoundProPlugin* plugin, void* parentWindow);
    void (*destroyGUI)(SoundProPlugin* plugin);
    void (*getGUISize)(SoundProPlugin* plugin, uint32_t* width, uint32_t* height);
    void (*setGUIScale)(SoundProPlugin* plugin, float scale);

} PluginAPI;

// Entry point (must be exported)
const PluginAPI* SoundProGetPluginAPI();

#ifdef __cplusplus
}
#endif

#endif // SOUNDPRO_PLUGIN_API_H
```

### 1.2 Example Plugin Implementation

```cpp
// example_gain_plugin.cpp

#include "soundpro_plugin_api.h"
#include <cmath>
#include <cstring>

// Plugin instance data
struct SimpleGain {
    float gain;                // Linear gain (0.0 - 2.0)
    float smoothedGain;        // Smoothed for zipper noise prevention
    const HostCallbacks* host;
    void* hostContext;
};

// Parameter IDs
enum {
    PARAM_GAIN = 0
};

// Plugin descriptor
static const ParameterInfo s_parameters[] = {
    {
        .id = PARAM_GAIN,
        .name = "Gain",
        .label = "Gain",
        .type = PARAM_TYPE_FLOAT,
        .minValue = -60.0,     // dB
        .maxValue = +12.0,     // dB
        .defaultValue = 0.0,
        .stepSize = 0.1,
        .choices = nullptr,
        .numChoices = 0
    }
};

static const PluginDescriptor s_descriptor = {
    .id = "com.example.simple-gain",
    .name = "Simple Gain",
    .vendor = "Example Audio",
    .version = "1.0.0",
    .type = PLUGIN_TYPE_EFFECT,
    .numInputs = 2,
    .numOutputs = 2,
    .supportsSidechain = false,
    .supportsMultiMono = true,
    .numParameters = 1,
    .parameters = s_parameters,
    .latency = 0
};

// Implementation
static SoundProPlugin* create(const HostCallbacks* callbacks, void* hostContext) {
    SimpleGain* plugin = new SimpleGain();
    plugin->gain = 1.0f;
    plugin->smoothedGain = 1.0f;
    plugin->host = callbacks;
    plugin->hostContext = hostContext;
    return reinterpret_cast<SoundProPlugin*>(plugin);
}

static void destroy(SoundProPlugin* plugin) {
    delete reinterpret_cast<SimpleGain*>(plugin);
}

static const PluginDescriptor* getDescriptor() {
    return &s_descriptor;
}

static bool initialize(SoundProPlugin* plugin, const AudioFormat* format) {
    // Setup plugin for given sample rate/buffer size
    return true;
}

static void shutdown(SoundProPlugin* plugin) {
    // Cleanup
}

static void reset(SoundProPlugin* plugin) {
    SimpleGain* gain = reinterpret_cast<SimpleGain*>(plugin);
    gain->smoothedGain = gain->gain;
}

static void processAudio(
    SoundProPlugin* plugin,
    const float** inputs,
    float** outputs,
    uint32_t numSamples
) {
    SimpleGain* gain = reinterpret_cast<SimpleGain*>(plugin);

    // Smooth gain changes (prevent zipper noise)
    const float smoothing = 0.999f;

    for (uint32_t i = 0; i < numSamples; ++i) {
        gain->smoothedGain = gain->smoothedGain * smoothing + gain->gain * (1.0f - smoothing);

        outputs[0][i] = inputs[0][i] * gain->smoothedGain;  // Left
        outputs[1][i] = inputs[1][i] * gain->smoothedGain;  // Right
    }
}

static void setParameter(SoundProPlugin* plugin, uint32_t id, double value) {
    SimpleGain* gain = reinterpret_cast<SimpleGain*>(plugin);

    if (id == PARAM_GAIN) {
        // Convert dB to linear
        gain->gain = std::pow(10.0f, value / 20.0f);
    }
}

static double getParameter(SoundProPlugin* plugin, uint32_t id) {
    SimpleGain* gain = reinterpret_cast<SimpleGain*>(plugin);

    if (id == PARAM_GAIN) {
        // Convert linear to dB
        return 20.0 * std::log10(gain->gain);
    }
    return 0.0;
}

// Export plugin API
static PluginAPI s_api = {
    .create = create,
    .destroy = destroy,
    .getDescriptor = getDescriptor,
    .initialize = initialize,
    .shutdown = shutdown,
    .reset = reset,
    .processAudio = processAudio,
    .processSidechain = nullptr,
    .setParameter = setParameter,
    .getParameter = getParameter,
    .getParameterText = nullptr,
    .getStateSize = nullptr,
    .getState = nullptr,
    .setState = nullptr,
    .createGUI = nullptr,
    .destroyGUI = nullptr,
    .getGUISize = nullptr,
    .setGUIScale = nullptr
};

extern "C" const PluginAPI* SoundProGetPluginAPI() {
    return &s_api;
}
```

---

## 2. Control Surface API

### 2.1 Control Surface Protocol

**Language:** C++

```cpp
// soundpro_control_surface_api.h

#ifndef SOUNDPRO_CONTROL_SURFACE_API_H
#define SOUNDPRO_CONTROL_SURFACE_API_H

#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

// Control types
typedef enum {
    CONTROL_TYPE_FADER,
    CONTROL_TYPE_ROTARY,
    CONTROL_TYPE_BUTTON,
    CONTROL_TYPE_LED,
    CONTROL_TYPE_LCD,
    CONTROL_TYPE_METER
} ControlType;

// Control events (surface → host)
typedef struct {
    uint8_t channel;
    ControlType type;
    float value;               // Normalized 0.0-1.0
} ControlEvent;

// Control updates (host → surface)
typedef struct {
    uint8_t channel;
    ControlType type;
    float value;               // Normalized 0.0-1.0
    const char* text;          // For LCD displays
} ControlUpdate;

// Device capabilities
typedef struct {
    const char* deviceName;
    const char* manufacturer;
    const char* version;

    uint8_t numFaders;
    uint8_t numRotaries;
    uint8_t numButtons;
    uint8_t numLCDs;
    uint8_t numMeters;

    bool supportsMotorizedFaders;
    bool supportsTouch;
    bool supportsColor;
} DeviceCapabilities;

// Control surface callbacks (surface → host)
typedef struct {
    void (*onControlEvent)(void* context, const ControlEvent* event);
    void (*onTransportButton)(void* context, const char* button);  // play, stop, record, etc.
} SurfaceCallbacks;

// Control surface instance
typedef struct ControlSurface ControlSurface;

// Control surface API
typedef struct {
    // Discovery
    ControlSurface* (*create)(const char* deviceId);
    void (*destroy)(ControlSurface* surface);

    // Device info
    const DeviceCapabilities* (*getCapabilities)(ControlSurface* surface);

    // Connection
    bool (*connect)(ControlSurface* surface);
    void (*disconnect)(ControlSurface* surface);
    bool (*isConnected)(ControlSurface* surface);

    // Callbacks
    void (*setCallbacks)(ControlSurface* surface, const SurfaceCallbacks* callbacks, void* context);

    // Control updates (host → surface)
    void (*updateFader)(ControlSurface* surface, uint8_t channel, float value);
    void (*updateMeter)(ControlSurface* surface, uint8_t channel, float level);
    void (*updateLCD)(ControlSurface* surface, uint8_t row, const char* text);
    void (*updateLED)(ControlSurface* surface, uint8_t ledId, bool state);

    // Bank switching
    void (*setChannelOffset)(ControlSurface* surface, uint8_t offset);

} ControlSurfaceAPI;

#ifdef __cplusplus
}
#endif

#endif // SOUNDPRO_CONTROL_SURFACE_API_H
```

### 2.2 Example: Mackie Control Universal Implementation

```cpp
// mcu_surface.cpp

#include "soundpro_control_surface_api.h"
#include <cstring>

struct MCUSurface {
    bool connected;
    uint8_t channelOffset;
    SurfaceCallbacks callbacks;
    void* callbackContext;
};

static const DeviceCapabilities s_mcuCapabilities = {
    .deviceName = "Mackie Control Universal",
    .manufacturer = "Mackie",
    .version = "1.0",
    .numFaders = 8,
    .numRotaries = 8,
    .numButtons = 40,
    .numLCDs = 2,
    .numMeters = 8,
    .supportsMotorizedFaders = true,
    .supportsTouch = true,
    .supportsColor = false
};

static ControlSurface* create(const char* deviceId) {
    MCUSurface* surface = new MCUSurface();
    surface->connected = false;
    surface->channelOffset = 0;
    return reinterpret_cast<ControlSurface*>(surface);
}

static void destroy(ControlSurface* surface) {
    delete reinterpret_cast<MCUSurface*>(surface);
}

static const DeviceCapabilities* getCapabilities(ControlSurface* surface) {
    return &s_mcuCapabilities;
}

static bool connect(ControlSurface* surface) {
    MCUSurface* mcu = reinterpret_cast<MCUSurface*>(surface);
    // Initialize MIDI connection to MCU
    mcu->connected = true;
    return true;
}

static void updateFader(ControlSurface* surface, uint8_t channel, float value) {
    MCUSurface* mcu = reinterpret_cast<MCUSurface*>(surface);
    if (!mcu->connected) return;

    // Send MIDI pitch bend message to move motorized fader
    uint16_t midiValue = static_cast<uint16_t>(value * 16383.0f);
    uint8_t midiMsg[3] = {
        0xE0 | channel,
        midiValue & 0x7F,
        (midiValue >> 7) & 0x7F
    };
    // sendMIDI(midiMsg, 3);
}

static ControlSurfaceAPI s_api = {
    .create = create,
    .destroy = destroy,
    .getCapabilities = getCapabilities,
    .connect = connect,
    .disconnect = nullptr,
    .isConnected = nullptr,
    .setCallbacks = nullptr,
    .updateFader = updateFader,
    .updateMeter = nullptr,
    .updateLCD = nullptr,
    .updateLED = nullptr,
    .setChannelOffset = nullptr
};

extern "C" const ControlSurfaceAPI* SoundProGetControlSurfaceAPI() {
    return &s_api;
}
```

---

## 3. Calibration Device API

### 3.1 Measurement Microphone Interface

```cpp
// soundpro_calibration_api.h

#ifndef SOUNDPRO_CALIBRATION_API_H
#define SOUNDPRO_CALIBRATION_API_H

#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

// Measurement types
typedef enum {
    MEASUREMENT_SINE_SWEEP,
    MEASUREMENT_MLS,
    MEASUREMENT_PINK_NOISE,
    MEASUREMENT_WHITE_NOISE
} MeasurementType;

// Measurement configuration
typedef struct {
    MeasurementType type;
    uint32_t sampleRate;
    float startFreq;           // Hz
    float endFreq;             // Hz
    float duration;            // seconds
    float calibrationGain;     // dB (from .cal file)
} MeasurementConfig;

// Impulse response
typedef struct {
    float* samples;
    uint32_t numSamples;
    uint32_t sampleRate;
} ImpulseResponse;

// Frequency response
typedef struct {
    float* frequencies;        // Hz
    float* magnitudes;         // dB
    float* phases;             // radians
    uint32_t numPoints;
} FrequencyResponse;

// Room acoustic parameters
typedef struct {
    float rt60[7];             // 125, 250, 500, 1k, 2k, 4k, 8k Hz
    float edt[7];              // Early decay time
    float c50[7];              // Clarity (50ms)
    float c80[7];              // Clarity (80ms)
    float d50[7];              // Definition
    float sti;                 // Speech Transmission Index
} RoomAcoustics;

// Device info
typedef struct {
    const char* name;
    const char* manufacturer;
    const char* serialNumber;
    bool hasCalibrationFile;
    const char* calFilePath;
} DeviceInfo;

// Calibration device instance
typedef struct CalibrationDevice CalibrationDevice;

// Calibration device API
typedef struct {
    // Device management
    CalibrationDevice* (*create)(const char* deviceId);
    void (*destroy)(CalibrationDevice* device);
    DeviceInfo (*getInfo)(CalibrationDevice* device);

    // Calibration
    bool (*loadCalibrationFile)(CalibrationDevice* device, const char* path);
    void (*applyCalibration)(CalibrationDevice* device, float* buffer, uint32_t numSamples);

    // Measurement
    bool (*startMeasurement)(CalibrationDevice* device, const MeasurementConfig* config);
    void (*stopMeasurement)(CalibrationDevice* device);
    bool (*isRunning)(CalibrationDevice* device);

    // Results
    ImpulseResponse* (*getImpulseResponse)(CalibrationDevice* device);
    FrequencyResponse* (*getFrequencyResponse)(CalibrationDevice* device);
    RoomAcoustics* (*getRoomAcoustics)(CalibrationDevice* device);

    // Cleanup
    void (*freeImpulseResponse)(ImpulseResponse* ir);
    void (*freeFrequencyResponse)(FrequencyResponse* fr);
    void (*freeRoomAcoustics)(RoomAcoustics* ra);

} CalibrationDeviceAPI;

#ifdef __cplusplus
}
#endif

#endif // SOUNDPRO_CALIBRATION_API_H
```

---

## 4. AI Model Extension API

### 4.1 Neural Model Interface

**Language:** Python (with C++ bridge)

```python
# soundpro_ai_model.py

from abc import ABC, abstractmethod
from typing import Dict, Optional
import numpy as np

class SoundProAIModel(ABC):
    """Base class for AI model extensions"""

    @abstractmethod
    def initialize(self, config: Dict) -> None:
        """
        Initialize the model with given configuration.

        Args:
            config: Dictionary containing model parameters
                - model_path: Path to model weights
                - device: 'cpu' or 'cuda'
                - batch_size: Processing batch size
        """
        pass

    @abstractmethod
    def process(self, audio: np.ndarray, sr: int, params: Dict) -> np.ndarray:
        """
        Process audio through the model.

        Args:
            audio: Input audio array (samples x channels)
            sr: Sample rate
            params: Model-specific parameters

        Returns:
            Processed audio array
        """
        pass

    @abstractmethod
    def get_metadata(self) -> Dict:
        """
        Return model metadata.

        Returns:
            Dictionary with keys:
                - id: Unique model ID
                - name: Display name
                - version: Model version
                - type: Model type (separation, enhancement, etc.)
                - latency_ms: Expected processing latency
                - gpu_required: Whether GPU is required
                - gpu_recommended: Whether GPU is recommended
        """
        pass

    def get_parameters(self) -> Dict:
        """
        Return available parameters for this model.

        Returns:
            Dictionary of parameter definitions:
                {
                    'param_name': {
                        'type': 'float' | 'int' | 'bool' | 'choice',
                        'min': min_value,
                        'max': max_value,
                        'default': default_value,
                        'choices': [...] (for 'choice' type)
                    }
                }
        """
        return {}

    def cleanup(self) -> None:
        """Cleanup model resources"""
        pass
```

### 4.2 Example: Stem Separation Model

```python
# stem_separator_model.py

import numpy as np
import torch
from soundpro_ai_model import SoundProAIModel

class StemSeparatorModel(SoundProAIModel):
    def __init__(self):
        self.model = None
        self.device = 'cpu'

    def initialize(self, config: dict) -> None:
        model_path = config.get('model_path', 'demucs_v4.pth')
        self.device = config.get('device', 'cpu')

        # Load pretrained Demucs model
        self.model = torch.load(model_path, map_location=self.device)
        self.model.eval()

    def process(self, audio: np.ndarray, sr: int, params: dict) -> np.ndarray:
        """
        Separate audio into stems: vocals, drums, bass, other

        Returns:
            Array of shape (4, samples, channels) for 4 stems
        """
        # Convert to torch tensor
        audio_tensor = torch.from_numpy(audio).float().to(self.device)

        # Add batch dimension
        audio_tensor = audio_tensor.unsqueeze(0)

        # Run inference
        with torch.no_grad():
            stems = self.model(audio_tensor)

        # Convert back to numpy
        stems_np = stems.squeeze(0).cpu().numpy()

        return stems_np  # Shape: (4, samples, channels)

    def get_metadata(self) -> dict:
        return {
            'id': 'com.soundpro.models.stem-separator',
            'name': 'AI Stem Separator',
            'version': '2.0.0',
            'type': 'source_separation',
            'latency_ms': 500,
            'gpu_required': False,
            'gpu_recommended': True
        }

    def get_parameters(self) -> dict:
        return {
            'separation_quality': {
                'type': 'choice',
                'choices': ['fast', 'balanced', 'high'],
                'default': 'balanced'
            },
            'output_stems': {
                'type': 'choice',
                'choices': ['all', 'vocals_only', 'instrumental'],
                'default': 'all'
            }
        }

    def cleanup(self) -> None:
        del self.model
        if torch.cuda.is_available():
            torch.cuda.empty_cache()

# Register model
def create_model() -> SoundProAIModel:
    return StemSeparatorModel()
```

### 4.3 Model Manifest File

```yaml
# stem_separator.yaml

id: com.soundpro.models.stem-separator
version: 2.0.0
name: AI Stem Separator
description: Separate audio into vocals, drums, bass, and other stems
author: SoundPro Team
license: MIT

type: source_separation
category: audio_processing

engine: pytorch
python_version: ">=3.8"

dependencies:
  - torch>=2.0.0
  - numpy>=1.20.0
  - scipy>=1.7.0

model_files:
  - demucs_v4.pth
  - config.json

gpu_support:
  required: false
  recommended: true
  vram_required_mb: 4096

performance:
  latency_ms: 500
  realtime_factor: 0.1  # 10x faster than real-time on GPU

inputs:
  - name: stereo_mix
    type: audio
    channels: 2
    sample_rate: [44100, 48000]

outputs:
  - name: vocals
    channels: 2
  - name: drums
    channels: 2
  - name: bass
    channels: 2
  - name: other
    channels: 2

parameters:
  separation_quality:
    type: choice
    choices: [fast, balanced, high]
    default: balanced
    description: Trade-off between speed and quality

  output_stems:
    type: choice
    choices: [all, vocals_only, instrumental]
    default: all
    description: Which stems to output
```

---

## 5. Scripting & Automation API

### 5.1 Lua Scripting Interface

**Language:** Lua 5.4

```lua
-- soundpro_script_api.lua

-- Session Management
session = {
    -- Get session metadata
    get_title = function() end,
    get_sample_rate = function() end,
    get_tempo = function() end,

    -- Playback control
    play = function() end,
    stop = function() end,
    record = function() end,

    -- Track management
    get_num_tracks = function() end,
    get_track = function(index) end,
    get_audio_tracks = function() end,
    get_selected_tracks = function() end,

    -- Marker management
    add_marker = function(time, name) end,
    get_markers = function() end,
}

-- Track API
track = {
    -- Properties
    get_name = function(track) end,
    set_name = function(track, name) end,
    get_color = function(track) end,
    set_color = function(track, color) end,

    -- Mixer
    get_volume = function(track) end,  -- Returns dB
    set_volume = function(track, db) end,
    get_pan = function(track) end,     -- Returns -100 to +100
    set_pan = function(track, pan) end,

    -- State
    get_mute = function(track) end,
    set_mute = function(track, muted) end,
    get_solo = function(track) end,
    set_solo = function(track, solo) end,

    -- Clips
    get_clips = function(track) end,
    add_clip = function(track, audioFile, startTime) end,

    -- DSP
    insert_plugin = function(track, slot, pluginId) end,
    remove_plugin = function(track, slot) end,
    get_plugin = function(track, slot) end,

    -- Analysis
    get_peak_level = function(track) end,   -- Returns dBFS
    get_loudness = function(track) end,     -- Returns LUFS
}

-- Clip API
clip = {
    get_name = function(clip) end,
    get_start_time = function(clip) end,
    set_start_time = function(clip, time) end,
    get_duration = function(clip) end,

    set_clip_gain = function(clip, db) end,
    set_fade_in = function(clip, duration, curve) end,
    set_fade_out = function(clip, duration, curve) end,
}

-- Plugin API
plugin = {
    get_name = function(plugin) end,
    get_parameter = function(plugin, paramId) end,
    set_parameter = function(plugin, paramId, value) end,
    get_bypass = function(plugin) end,
    set_bypass = function(plugin, bypass) end,
}

-- Utility Functions
utils = {
    -- Conversions
    db_to_linear = function(db) end,
    linear_to_db = function(linear) end,

    -- Time
    seconds_to_bars = function(seconds) end,
    bars_to_seconds = function(bars) end,

    -- Logging
    log = function(message) end,
    warn = function(message) end,
    error = function(message) end,
}
```

### 5.2 Example Scripts

**Normalize All Tracks:**
```lua
-- normalize_tracks.lua

function normalize_all_tracks(target_db)
    target_db = target_db or -18.0

    local tracks = session.get_audio_tracks()
    local count = 0

    for _, track in ipairs(tracks) do
        local peak = track:get_peak_level()
        local gain = target_db - peak

        -- Apply gain to all clips on track
        local clips = track:get_clips()
        for _, clip in ipairs(clips) do
            clip:set_clip_gain(gain)
        end

        count = count + 1
    end

    utils.log(string.format("Normalized %d tracks to %.1f dBFS", count, target_db))
end

-- Run
normalize_all_tracks(-18.0)
```

**Batch Export Stems:**
```lua
-- export_stems.lua

function export_stems(output_dir)
    output_dir = output_dir or "./stems"

    local tracks = session.get_audio_tracks()

    for i, track in ipairs(tracks) do
        local track_name = track:get_name()
        local filename = string.format("%s/%02d_%s.wav", output_dir, i, track_name)

        -- Solo this track
        track:set_solo(true)

        -- Export
        session.export_audio(filename, {
            format = "wav",
            bit_depth = 24,
            sample_rate = 48000
        })

        -- Unsolo
        track:set_solo(false)

        utils.log("Exported: " .. filename)
    end

    utils.log("Stem export complete!")
end

-- Run
export_stems("./output/stems")
```

**Auto-Color Tracks by Type:**
```lua
-- color_tracks.lua

function color_tracks_by_type()
    local colors = {
        vocal = "#FF5733",
        drum = "#33FF57",
        bass = "#3357FF",
        guitar = "#FF33F5",
        keys = "#F5FF33",
        default = "#888888"
    }

    local tracks = session.get_audio_tracks()

    for _, track in ipairs(tracks) do
        local name = track:get_name():lower()
        local color = colors.default

        for type, type_color in pairs(colors) do
            if string.find(name, type) then
                color = type_color
                break
            end
        end

        track:set_color(color)
    end

    utils.log("Track coloring complete!")
end

-- Run
color_tracks_by_type()
```

---

## 6. REST API (Remote Control)

### 6.1 HTTP API Endpoints

**Base URL:** `http://localhost:8080/api/v1`

**Authentication:** API key in header `X-SoundPro-API-Key`

#### Session Management

```
GET /session
    Returns current session metadata

POST /session/new
    Create new session
    Body: {
        "title": "New Project",
        "sampleRate": 48000,
        "bitDepth": 24,
        "tempo": 120
    }

POST /session/open
    Open existing session
    Body: {
        "path": "/path/to/session.spro"
    }

POST /session/save
    Save current session
```

#### Transport Control

```
POST /transport/play
    Start playback

POST /transport/stop
    Stop playback

POST /transport/record
    Start recording

GET /transport/position
    Returns current playhead position (seconds)

POST /transport/position
    Set playhead position
    Body: {
        "position": 10.5
    }
```

#### Track Management

```
GET /tracks
    Returns list of all tracks

GET /tracks/{id}
    Returns specific track info

POST /tracks/{id}/volume
    Set track volume
    Body: {
        "volume": -6.0  // dB
    }

POST /tracks/{id}/mute
    Mute/unmute track
    Body: {
        "mute": true
    }
```

#### Compliance Monitoring

```
GET /compliance/status
    Returns current compliance status
    Response: {
        "standard": "EBU-R128",
        "integratedLoudness": -23.2,
        "truePeak": -1.2,
        "passed": true
    }

POST /compliance/check
    Run compliance check
    Body: {
        "standard": "EBU-R128"
    }

GET /compliance/report
    Generate and download compliance report (PDF)
```

---

## 7. SDK Documentation & Examples

### 7.1 Plugin Development Quick Start

**1. Setup Development Environment:**

```bash
# Clone SoundPro SDK
git clone https://github.com/soundpro/sdk.git
cd sdk

# Install dependencies
cmake -B build -S .
cmake --build build
```

**2. Create Plugin Project:**

```bash
mkdir my_plugin
cd my_plugin

# Copy plugin template
cp -r ../sdk/examples/plugin_template/* .

# Edit my_plugin.cpp
```

**3. Build Plugin:**

```cmake
# CMakeLists.txt

cmake_minimum_required(VERSION 3.15)
project(MyPlugin VERSION 1.0.0)

# Find SoundPro SDK
find_package(SoundProSDK REQUIRED)

# Create plugin library
add_library(my_plugin SHARED
    my_plugin.cpp
)

target_link_libraries(my_plugin PRIVATE
    SoundProSDK::PluginAPI
)

# Install to SoundPro plugins folder
install(TARGETS my_plugin
    DESTINATION "~/.soundpro/plugins"
)
```

**4. Test Plugin:**

```bash
cmake --build build --target install

# Launch SoundPro
soundpro --scan-plugins
```

### 7.2 Control Surface Development Guide

**Example: Custom MIDI Controller Mapping**

```cpp
// custom_controller.cpp

#include "soundpro_control_surface_api.h"
#include <RtMidi.h>

class CustomMIDIController {
public:
    CustomMIDIController() {
        midiIn = new RtMidiIn();

        // Open MIDI port
        midiIn->openPort(0);

        // Set callback
        midiIn->setCallback(&midiCallback, this);
    }

    static void midiCallback(double timeStamp, std::vector<unsigned char>* message, void* userData) {
        CustomMIDIController* controller = static_cast<CustomMIDIController*>(userData);

        if (message->size() < 3) return;

        uint8_t status = (*message)[0];
        uint8_t data1 = (*message)[1];
        uint8_t data2 = (*message)[2];

        // Parse MIDI message
        if ((status & 0xF0) == 0xB0) {
            // Control Change
            controller->handleCC(data1, data2);
        }
    }

    void handleCC(uint8_t cc, uint8_t value) {
        // Map CC to fader
        if (cc >= 20 && cc <= 27) {
            uint8_t faderIndex = cc - 20;
            float normalizedValue = value / 127.0f;

            // Notify host
            if (callbacks.onControlEvent) {
                ControlEvent event = {
                    .channel = faderIndex,
                    .type = CONTROL_TYPE_FADER,
                    .value = normalizedValue
                };
                callbacks.onControlEvent(callbackContext, &event);
            }
        }
    }

private:
    RtMidiIn* midiIn;
    SurfaceCallbacks callbacks;
    void* callbackContext;
};
```

---

## Summary

SoundPro's API ecosystem provides:

1. **Plugin API:** C/C++ interface for audio effects and instruments
2. **Control Surface API:** Hardware integration for mixing consoles
3. **Calibration API:** Measurement microphone and room analysis
4. **AI Model API:** Python-based neural network extensions
5. **Scripting API:** Lua for workflow automation
6. **REST API:** Remote control via HTTP

**Design Principles:**
- **Real-time safety:** No allocations, locks, or blocking in audio thread
- **Thread-safety:** Clear ownership and synchronization primitives
- **Cross-platform:** Works on Windows, macOS, Linux
- **Backward compatibility:** Versioned APIs with migration paths

**Next Steps:**
1. Publish SDK documentation website
2. Create video tutorials for plugin development
3. Build example plugins (EQ, compressor, reverb)
4. Host SDK on GitHub with CI/CD pipeline
5. Organize plugin developer community (Discord, forum)

---

**END OF API & SDK REFERENCE**
