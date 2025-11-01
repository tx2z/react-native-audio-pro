# Testing Plan: iOS Audio Session Options (mixWithOthers & duckOthers)

## Overview

This document outlines the comprehensive testing strategy for the new `mixWithOthers` and `duckOthers` configuration options added to react-native-audio-pro. The tests are designed to verify the feature works correctly while ensuring no regressions in existing functionality.

## Test Environment

### Required Devices
- **iOS Device** (physical device preferred): iPhone running iOS 15.1 or higher
- **iOS Simulator**: For basic functional testing
- **Android Device** (optional): To verify no unintended side effects

### Required Apps for Testing
- **Spotify** or **Apple Music**: For audio mixing tests
- **Google Maps** or **Waze**: For navigation audio interaction tests
- **Any podcast app**: For additional audio mixing scenarios

### Test Build Configuration
```bash
# Ensure you're testing the correct version
git branch  # Should show: add-mixWithOthers-option
yarn typecheck
yarn lint
```

---

## Testing Phases

### Phase 1: Pre-Implementation Baseline Tests

**Purpose:** Establish baseline behavior before changes to verify no regressions.

#### 1.1 Basic Playback (Control Test)
- [ ] **Test**: Play audio track in foreground
  - **Expected**: Audio plays normally
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Pause/Resume audio
  - **Expected**: Pause and resume work correctly
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Seek to different positions
  - **Expected**: Seeking works accurately
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 1.2 Background Playback (Control Test)
- [ ] **Test**: Background app while audio playing
  - **Expected**: Audio continues playing
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Lock screen controls appear
  - **Expected**: Play/pause/seek controls visible on lock screen
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 1.3 Type Checking (Pre-change)
- [ ] **Test**: Run `yarn typecheck`
  - **Expected**: No TypeScript errors
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Run `yarn lint`
  - **Expected**: No linting errors
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

### Phase 2: Post-Implementation Compilation Tests

**Purpose:** Verify the code changes compile and type-check correctly.

#### 2.1 TypeScript Type Checking
- [ ] **Test**: Run `yarn typecheck`
  - **Expected**: No TypeScript errors (new types recognized)
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 2.2 Linting
- [ ] **Test**: Run `yarn lint`
  - **Expected**: No linting errors
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 2.3 iOS Build
- [ ] **Test**: Build iOS app (example app)
  - **Command**: `yarn example ios`
  - **Expected**: Builds without errors
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 2.4 Android Build (Regression Check)
- [ ] **Test**: Build Android app
  - **Command**: `yarn example android`
  - **Expected**: Builds without errors (unaffected by iOS-only changes)
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

### Phase 3: Feature-Specific Tests (mixWithOthers)

**Purpose:** Test the `mixWithOthers` option functionality.

#### 3.1 Configuration Applied
- [ ] **Test**: Configure with `mixWithOthers: true`
  ```typescript
  AudioPro.configure({
    contentType: AudioProContentType.SPEECH,
    mixWithOthers: true
  });
  ```
  - **Expected**: No errors, configuration accepted
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 3.2 Foreground Audio Mixing
- [ ] **Test**: Start Spotify → Play AudioPro track (foreground)
  - **Expected**: Both audios play at full volume
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Start Apple Music → Play AudioPro track (foreground)
  - **Expected**: Both audios play simultaneously
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 3.3 Background Audio Activation (Critical Test)
- [ ] **Test**: Background app → Start Spotify → Trigger AudioPro from background
  - **Setup**:
    1. Background the test app
    2. Start playing Spotify
    3. Trigger audio playback via simulated geofence or background task
  - **Expected**: AudioPro audio starts successfully from background state
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Verify no "Audio session activation failed" errors
  - **Expected**: No errors in console/Sentry
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 3.4 Lock Screen Behavior
- [ ] **Test**: Lock screen controls appear with mixWithOthers
  - **Expected**: Both AudioPro and Spotify controls visible/functional
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

### Phase 4: Feature-Specific Tests (duckOthers)

**Purpose:** Test the `duckOthers` option functionality.

#### 4.1 Configuration Applied
- [ ] **Test**: Configure with `duckOthers: true`
  ```typescript
  AudioPro.configure({
    contentType: AudioProContentType.SPEECH,
    duckOthers: true
  });
  ```
  - **Expected**: No errors, configuration accepted
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 4.2 Audio Ducking Behavior
- [ ] **Test**: Start Spotify at 100% → Play AudioPro track
  - **Expected**:
    - Spotify volume lowers to ~30-50%
    - AudioPro plays at full volume
  - **Status**: ✅ / ❌
  - **Actual Spotify Volume**: _____% (estimated)
  - **Notes**: _____________________________

- [ ] **Test**: Stop AudioPro track
  - **Expected**: Spotify volume returns to 100%
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Pause AudioPro track
  - **Expected**: Spotify volume returns to 100%
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 4.3 Background Activation with Ducking
- [ ] **Test**: Background app → Start Apple Music → Trigger AudioPro playback
  - **Expected**:
    - AudioPro starts successfully from background
    - Apple Music volume ducks automatically
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 4.4 Ducking with Multiple Scenarios
- [ ] **Test**: Play navigation audio (Google Maps) → Play AudioPro
  - **Expected**: Both play with Maps audio ducked
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Play podcast → Play AudioPro
  - **Expected**: Podcast volume ducks
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

### Phase 5: Regression Tests (Existing Functionality)

**Purpose:** Ensure existing features still work correctly.

#### 5.1 Default Behavior (Neither Option Enabled)
- [ ] **Test**: Configure without mixWithOthers or duckOthers
  ```typescript
  AudioPro.configure({
    contentType: AudioProContentType.SPEECH
  });
  ```
  - **Expected**: Existing behavior (other audio stops when AudioPro plays)
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Start Spotify → Play AudioPro
  - **Expected**: Spotify stops/pauses (original behavior)
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 5.2 Other Configuration Options
- [ ] **Test**: `contentType: MUSIC` still works
  - **Expected**: Audio session uses .default mode
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: `contentType: SPEECH` still works
  - **Expected**: Audio session uses .spokenAudio mode
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: `debug: true` logging works
  - **Expected**: Console shows debug logs including audio session config
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 5.3 Playback Controls
- [ ] **Test**: Play/Pause/Resume after adding options
  - **Expected**: All controls work normally
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Seek operations
  - **Expected**: Seeking works correctly
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Volume control
  - **Expected**: setVolume() works independently of ducking
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Playback speed
  - **Expected**: setPlaybackSpeed() works correctly
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 5.4 Lock Screen Controls
- [ ] **Test**: Lock screen controls with new options
  - **Expected**: Controls display and function correctly
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Artwork displays correctly
  - **Expected**: Album art shows on lock screen
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Next/Previous buttons (if enabled)
  - **Expected**: Remote events fire correctly
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

### Phase 6: App State Transition Tests

**Purpose:** Verify behavior during app state changes.

#### 6.1 Foreground → Background
- [ ] **Test**: Play audio → Background app
  - **Expected**: Audio continues playing
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 6.2 Background → Foreground
- [ ] **Test**: Audio playing in background → Open app
  - **Expected**: Audio continues, UI state correct
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 6.3 App Termination
- [ ] **Test**: Play audio → Force quit app
  - **Expected**: Audio stops gracefully, no crashes
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 6.4 Audio Interruptions
- [ ] **Test**: Play audio → Receive phone call
  - **Expected**:
    - Audio pauses during call
    - Audio resumes after call ends
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Play audio → Siri activation
  - **Expected**:
    - Audio pauses for Siri
    - Audio resumes after Siri closes
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Play audio → Timer/Alarm goes off
  - **Expected**:
    - Audio pauses for alarm
    - Audio resumes after alarm dismissed
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

### Phase 7: Edge Cases and Error Handling

**Purpose:** Test unusual scenarios and error conditions.

#### 7.1 Rapid State Changes
- [ ] **Test**: Rapidly start/stop audio multiple times
  - **Expected**: No crashes, state remains consistent
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Quickly switch between tracks
  - **Expected**: Audio session remains stable
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 7.2 Configuration Changes
- [ ] **Test**: Change mixWithOthers while audio playing
  - **Expected**: Takes effect on next play() call
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Toggle duckOthers between tracks
  - **Expected**: New setting applies correctly
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 7.3 Invalid Configurations
- [ ] **Test**: Set both mixWithOthers and duckOthers to true
  - **Expected**: Both options applied (no conflict)
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 7.4 System-Level Scenarios
- [ ] **Test**: Low battery mode enabled
  - **Expected**: Audio works normally
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Bluetooth audio (AirPods/car)
  - **Expected**: Audio routes correctly, options still work
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Wired headphones
  - **Expected**: Audio routes correctly
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Device speaker
  - **Expected**: Audio plays on speaker, options work
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 7.5 Network Conditions
- [ ] **Test**: Play remote audio with slow network
  - **Expected**: Audio buffers, no session errors
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

- [ ] **Test**: Play audio while offline (with cached/local files)
  - **Expected**: Audio plays normally
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

### Phase 8: Integration Tests (Pilgrimz App Specific)

**Purpose:** Test integration with the Pilgrimz app's geofence scenario.

#### 8.1 Geofence-Triggered Audio
- [ ] **Test**: Enter POI geofence while app backgrounded + Spotify playing
  - **Setup**:
    1. Configure AudioPro with `duckOthers: true`
    2. Background the app
    3. Start Spotify
    4. Enter a POI geofence
  - **Expected**:
    - POI audio starts from background
    - Spotify volume ducks
    - No Sentry errors (PILGRIMZ-APP-ES)
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 8.2 Multiple Rapid Geofence Entries
- [ ] **Test**: Enter multiple POIs in quick succession
  - **Expected**: Each POI audio plays correctly, no session conflicts
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 8.3 Watchdog Timer (Retry Logic)
- [ ] **Test**: Verify retry logic no longer needed
  - **Expected**: First playback attempt succeeds, no retries
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 8.4 Sentry Error Monitoring
- [ ] **Test**: Monitor Sentry for "Background audio failed" errors
  - **Duration**: 24-48 hours of testing
  - **Expected**: Zero occurrences of PILGRIMZ-APP-ES error
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

### Phase 9: Android Compatibility (Regression)

**Purpose:** Ensure changes don't affect Android platform.

#### 9.1 Android Build
- [ ] **Test**: Build Android app
  - **Expected**: Builds successfully (iOS-only changes ignored)
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 9.2 Android Playback
- [ ] **Test**: Play audio on Android device
  - **Expected**: Works normally, no errors
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

#### 9.3 Android TypeScript Types
- [ ] **Test**: Configure with iOS options on Android
  ```typescript
  AudioPro.configure({
    mixWithOthers: true  // Should be ignored on Android
  });
  ```
  - **Expected**: No errors, options silently ignored (iOS-only)
  - **Status**: ✅ / ❌
  - **Notes**: _____________________________

---

## Test Results Summary

### Overall Status
- **Phase 1 (Baseline)**: ✅ / ❌ - ___ / ___ tests passed
- **Phase 2 (Compilation)**: ✅ / ❌ - ___ / ___ tests passed
- **Phase 3 (mixWithOthers)**: ✅ / ❌ - ___ / ___ tests passed
- **Phase 4 (duckOthers)**: ✅ / ❌ - ___ / ___ tests passed
- **Phase 5 (Regression)**: ✅ / ❌ - ___ / ___ tests passed
- **Phase 6 (State Transitions)**: ✅ / ❌ - ___ / ___ tests passed
- **Phase 7 (Edge Cases)**: ✅ / ❌ - ___ / ___ tests passed
- **Phase 8 (Integration)**: ✅ / ❌ - ___ / ___ tests passed
- **Phase 9 (Android)**: ✅ / ❌ - ___ / ___ tests passed

### Critical Issues Found
1. _________________________________________
2. _________________________________________
3. _________________________________________

### Non-Critical Issues Found
1. _________________________________________
2. _________________________________________

---

## Testing Checklist Quick Reference

### Must-Pass Tests (Blocking)
- [ ] TypeScript compilation (yarn typecheck)
- [ ] Linting (yarn lint)
- [ ] iOS build succeeds
- [ ] Background audio activation works (Phase 3.3)
- [ ] Audio ducking works correctly (Phase 4.2)
- [ ] No regressions in default behavior (Phase 5.1)
- [ ] Lock screen controls work (Phase 5.4)
- [ ] No Sentry errors in Pilgrimz integration (Phase 8.4)

### Should-Pass Tests (Important)
- [ ] All audio mixing scenarios (Phase 3.2, 4.4)
- [ ] App state transitions (Phase 6)
- [ ] Audio interruptions (Phase 6.4)
- [ ] Bluetooth/wired audio (Phase 7.4)

### Nice-to-Have Tests (Optional)
- [ ] Rapid state changes (Phase 7.1)
- [ ] Network conditions (Phase 7.5)
- [ ] Low battery mode (Phase 7.4)

---

## Debug Logging

Enable debug logging to troubleshoot issues:

```typescript
AudioPro.configure({
  contentType: AudioProContentType.SPEECH,
  debug: true,  // Enable verbose logging
  mixWithOthers: true,
  duckOthers: true
});
```

Look for logs like:
```
[AudioPro] Audio session configured - mode: spokenAudio, mixWithOthers: true, duckOthers: true
```

---

## Rollback Plan

If critical issues are found:

1. **Revert changes**:
   ```bash
   git checkout main
   yarn install
   npx pod-install
   ```

2. **Document the issue**: Create GitHub issue with test results

3. **Fix and re-test**: Address issues and run tests again

---

## Sign-Off

### Tester Information
- **Name**: _____________________________
- **Date**: _____________________________
- **Device**: _____________________________
- **iOS Version**: _____________________________

### Test Completion
- [ ] All critical tests passed
- [ ] No blocking issues found
- [ ] Ready for PR submission
- [ ] Ready for Pilgrimz integration

**Signature**: _____________________________

---

## Notes and Observations

_Use this space to document any additional observations, performance notes, or unexpected behaviors during testing._

_______________________________________________________________
_______________________________________________________________
_______________________________________________________________
_______________________________________________________________
_______________________________________________________________
