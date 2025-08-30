# B-Scan Development Guide

This guide covers everything you need to set up, build, test, and contribute to B-Scan's universal inventory management system.

## Quick Start

### Prerequisites

- **Android Studio** - Ladybug or newer (recommended: latest stable)
- **JDK 17** - Required for Kotlin compilation
- **Android SDK** - API levels 29-35
- **Git** - For version control and submodules
- **NFC-enabled device** - For testing identification workflows

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/your-org/b-scan.git
cd b-scan

# Essential setup after cloning (REQUIRED)
git submodule update --init --recursive  # Initialize 1100+ real RFID test data

# Copy local properties template and configure SDK path
cp local.properties.template local.properties
# Edit local.properties to set sdk.dir path to your Android SDK

# Open in Android Studio
# File → Open → Select b-scan directory
# Sync project when prompted
```

## Development Commands

### Building

```bash
# Build debug APK
./gradlew assembleDebug

# Build release APK (uses debug signing for testing)
./gradlew assembleRelease

# Install to connected device (automatically launches app)
./gradlew installDebug

# Clean build
./gradlew clean
```

### Testing

B-Scan uses **real RFID data** for comprehensive testing, making it unique among inventory management apps.

```bash
# Run all unit tests (uses real RFID data by default) 
./gradlew testDebugUnitTest

# Run specific test patterns
./gradlew testDebugUnitTest --tests "*ComponentRepository*"  # Component system tests
./gradlew testDebugUnitTest --tests "*Integration*"         # Integration tests
./gradlew testDebugUnitTest --tests "*Decoder*"             # Tag decoder tests

# Instrumented tests (UI and device hardware)
./gradlew connectedDebugAndroidTest
./gradlew connectedDebugAndroidTest --tests "*E2ETest"      # End-to-end workflows
./gradlew connectedDebugAndroidTest --tests "*PerformanceTest"  # Threading validation

# CI-optimised instrumented tests
./gradlew connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.bscan.CIBasicTest
```

### Advanced Testing

```bash
# Comprehensive end-to-end testing with emulator management
./run-e2e-tests.sh              # Full E2E test suite with automatic emulator setup
./run-e2e-tests.sh --ci         # CI-optimised basic tests only

# Manual emulator testing
adb devices                     # Check connected devices
./gradlew connectedDebugAndroidTest --info --continue
```

### Code Quality & Performance

```bash
# Test coverage and code quality
./gradlew jacocoTestReport  # Generate detailed test coverage report
./gradlew lint              # Run lint checks
./gradlew lintFix           # Auto-fix lint issues where possible

# Performance profiling and diagnostics
./gradlew installGitHooks       # Install conventional commit enforcement

# Cache and performance analysis
./gradlew testDebugUnitTest --tests "*Cache*"     # Test caching layer
./gradlew testDebugUnitTest --tests "*Performance*"  # Threading validation
```

## Test Data Integration

### Real RFID Tag Database

B-Scan includes **1100+ real RFID tag dumps** from actual Bambu Lab filament reels:

```bash
# Test data structure
test-data/rfid-library/
├── PLA/PLA Basic/Black/A1B2C3D4/
│   ├── dump.json          # Raw tag dump
│   ├── decrypted.json     # Decrypted data
│   └── key.dic           # Derived keys
└── [Material]/[Variant]/[Color]/[TagUID]/
    └── ... (1100+ total combinations)
```

### Test Requirements

**For Physical Testing:**
- Android device with NFC enabled
- Real identification sources (RFID tags, QR codes, etc.)
- Various component types for comprehensive testing

**For Unit Testing:**
- No special hardware required
- Uses real tag data from submodule
- Validates against actual identification patterns

## Architecture

- **MVVM Pattern**: ViewModel manages UI state and business logic
- **Jetpack Compose**: Modern declarative UI framework
- **Material 3**: Latest Material Design components
- **Single Activity**: Simplified navigation architecture

## Key Files

- `MainActivity.kt`: Main entry point and NFC handling
- `MainViewModel.kt`: UI state management and tag processing
- `BambuTagDecoder.kt`: RFID tag data extraction logic
- `NfcManager.kt`: NFC hardware interface
- `ui/components/`: Reusable UI components
- `ui/screens/`: Main application screens

## Troubleshooting

### Build Issues
- Ensure Android SDK path is correct in local.properties
- Check that Java 17+ is configured in Android Studio

### NFC Issues  
- Verify device has NFC hardware support
- Ensure NFC is enabled in device settings
- Test with known working Bambu Lab tags
- Check logcat for NFC-related errors