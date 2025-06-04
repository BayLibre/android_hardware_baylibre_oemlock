# Migration Guide: OEM → Standard Flashing Commands + TA AVB Persist Values

## 🔄 Implementation Updates

This implementation has been updated to use **standard Android fastboot commands** and **TA AVB persistent storage** instead of proprietary OEM commands and environment variables.

## ❌ Legacy Implementation
```bash
# Old proprietary commands
fastboot oem unlock                    # ← Proprietary command
fastboot oem lock                      # ← Proprietary command

# Old environment variable storage
setenv fastboot.unlock_ability 1       # ← Environment variable dependency
```

## ✅ New Standard Implementation
```bash
# Standard Android commands
fastboot flashing unlock               # ← Standard Android command
fastboot flashing lock                 # ← Standard Android command
fastboot flashing get_unlock_ability   # ← Standard Android command

# Secure persistent storage
# Uses TA AVB with key "unlock_ability" # ← Secure RPMB storage
```

## 🔧 Technical Changes

### 1. **Fastboot Command Evolution**
```c
// Legacy proprietary commands
FASTBOOT_COMMAND_OEM_LOCK,
FASTBOOT_COMMAND_OEM_UNLOCK,

// Standard Android commands
FASTBOOT_COMMAND_FLASHING_LOCK,
FASTBOOT_COMMAND_FLASHING_UNLOCK,
FASTBOOT_COMMAND_FLASHING_GET_UNLOCK_ABILITY,
```

### 2. **Command Dispatch Table**
```c
// Legacy implementation
[FASTBOOT_COMMAND_OEM_LOCK] = {
    .command = "oem lock",
    .dispatch = oem_lock
},

// Standard implementation
[FASTBOOT_COMMAND_FLASHING_LOCK] = {
    .command = "flashing lock",
    .dispatch = flashing_lock
},
[FASTBOOT_COMMAND_FLASHING_GET_UNLOCK_ABILITY] = {
    .command = "flashing get_unlock_ability",
    .dispatch = flashing_get_unlock_ability
},
```

### 3. **Storage Backend Migration**
```c
// Legacy: Environment variables
static void set_unlock_ability_env(bool enabled) {
    env_set("fastboot.unlock_ability", enabled ? "1" : "0");
}

// Modern: TA AVB persistent values
static int avb_set_unlock_ability(uint32_t unlock_ability) {
    // Uses TA_AVB_CMD_WRITE_PERSIST_VALUE with key "unlock_ability"
    return writePersistValue(UNLOCK_ABILITY_KEY, unlock_ability);
}
```

### 4. **Android HAL Integration**
```cpp
// Legacy: Property-based
android::base::SetProperty("fastboot.unlock_ability", value);

// Modern: TA AVB persistent storage
writePersistValue(UNLOCK_ABILITY_KEY, unlock_ability_value);
```

## 🎯 Benefits of Migration

### 1. **Android Compliance**
- ✅ Standard AOSP commands
- ✅ Compatible with all fastboot tools
- ✅ Official Android documentation support

### 2. **Enhanced Security**
- ✅ RPMB secure storage (tamper-resistant)
- ✅ No environment variable dependencies
- ✅ OP-TEE secure world protection
- ✅ Persistent across factory resets

### 3. **Ecosystem Interoperability**
- ✅ Works with standard fastboot
- ✅ Compatible with third-party tools
- ✅ Universal automation scripts

### 4. **Cross-Platform Consistency**
- ✅ Shared storage between Android HAL and U-Boot
- ✅ Single source of truth in TA AVB
- ✅ State synchronization across reboots

## 📖 Official Android References

### Google AOSP Documentation
- [Locking/Unlocking the Bootloader](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking)
- [Android Verified Boot](https://source.android.com/docs/security/features/verifiedboot)
- Standard commands: `fastboot flashing lock/unlock`

### Android Fastboot Protocol
```bash
fastboot flashing unlock                # Standard unlock command
fastboot flashing lock                  # Standard lock command  
fastboot flashing get_unlock_ability    # Standard get unlock ability
fastboot getvar unlocked                # Standard unlock state query
fastboot getvar critical_unlocked       # Critical partition state query
```

### TA AVB Integration
```bash
# OP-TEE TA AVB persistent storage commands
TA_AVB_CMD_READ_PERSIST_VALUE    # Read persistent values from RPMB
TA_AVB_CMD_WRITE_PERSIST_VALUE   # Write persistent values to RPMB
```

## 🔄 Migration Guide

### For End Users
```bash
# Legacy method (proprietary)
fastboot oem unlock

# New method (standard Android + secure storage)
fastboot flashing unlock
```

### For Scripts and Automation
```bash
#!/bin/bash
# Legacy approach
# fastboot oem unlock

# Modern approach (standard Android + secure persistent storage)
fastboot flashing get_unlock_ability  # Check if unlock is allowed
fastboot flashing unlock              # Standard unlock command
```

### For Development Tools
```python
# Python fastboot wrapper
import subprocess

# Legacy approach
# subprocess.run(["fastboot", "oem", "unlock"])

# Modern approach (standard + persistent storage verification)
result = subprocess.run(["fastboot", "flashing", "get_unlock_ability"])
if result.returncode == 0:
    subprocess.run(["fastboot", "flashing", "unlock"])
```

### For Android HAL Integration
```cpp
// Legacy property-based approach
android::base::SetProperty("fastboot.unlock_ability", "1");

// Modern TA AVB persistent storage approach  
writePersistValue(UNLOCK_ABILITY_KEY, 1);
```

## ✅ Validation and Testing

### Compatibility Tests
```bash
# Verify standard command support
fastboot help | grep flashing

# Test unlock ability check
fastboot flashing get_unlock_ability  # Should return "1" if enabled

# Test unlock operation
fastboot flashing unlock

# Test lock operation  
fastboot flashing lock

# Verify current state
fastboot getvar unlocked
```

### TA AVB Storage Verification
```bash
# In U-Boot console (for debugging)
=> optee_avb read_persist unlock_ability
=> optee_avb write_persist unlock_ability 1

# Verify critical lock state (if implemented)
=> optee_avb read_persist critical_lock_state
```

### Expected Logs
```
U-Boot console:
INFO: Reading unlock ability from TA AVB persist storage
INFO: Unlock ability enabled via TA AVB
Device unlocked successfully via TA AVB

Android HAL logs:
I OemLock: TA AVB unlock_ability set to: 1
I OemLock: Wrote persist value 'unlock_ability': 1

Fastboot response:
OKAY [ 2.345s]
Finished. Total time: 2.375s
```

### State Consistency Verification
```bash
# Android side
adb logcat | grep -i "TA AVB"
adb shell getprop persist.vendor.oemlock.device_unlock_allowed

# U-Boot side  
fastboot flashing get_unlock_ability
fastboot getvar unlocked
```

## 🔒 Security Verification

### Persistent Storage Security
- ✅ Data stored in RPMB (replay-protected)
- ✅ OP-TEE secure world isolation
- ✅ No environment variable dependencies
- ✅ Tamper-resistant storage mechanism

### Cross-Platform Synchronization
- ✅ Android HAL and U-Boot use same TA AVB key
- ✅ State consistency across reboots
- ✅ Single source of truth in secure storage

The implementation now uses **standard Android fastboot commands** with **secure TA AVB persistent storage** for maximum compatibility and security within the Android ecosystem.