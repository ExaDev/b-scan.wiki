# Bambu Lab RFID Technical Specifications

This document provides complete technical specifications for Bambu Lab RFID tags used on filament reels. This information is essential for developers working with B-Scan's Bambu Lab RFID support.

## RFID Tag Overview

### Hardware Specifications

- **Protocol**: ISO 14443-A (Mifare Classic 1K)
- **Frequency**: 13.56MHz
- **Memory**: 1024 bytes (1KB) total
- **Block Structure**: 64 blocks × 16 bytes each
- **Security**: RSA signature protection + custom key derivation
- **Tags per Reel**: 2 identical tags for redundancy

### Physical Implementation

Each Bambu Lab filament reel contains **two identical RFID tags** with:
- **Same tray UID** (consumable unit identifier)
- **Different hardware UIDs** (individual chip identifiers)
- **Identical encrypted data** across both tags

## Data Structure

### Block Layout

```
Block 0:  [Manufacturer Data - Read Only]
Block 1:  [Primary Product Identifier]
Block 2:  [Secondary Product Data]
Block 3:  [Unused/Reserved]
Block 4:  [Production Information]
Block 5:  [Material Properties]
Block 6:  [Temperature Settings]
Block 7:  [Quality Control Data]
Blocks 8-15: [Extended Properties]
Blocks 16-63: [Encrypted User Data / Future Use]
```

### Key Data Elements

**Block 1 - Product Identifier (Most Critical)**
```
Format: "MaterialID:SeriesCode-ColorCode"
Example: "GFL00:A00-K0"
Length: Variable (typically 12-15 characters)
```

### Material ID Mapping

**Primary Materials:**
- `GFL00` = PLA Basic
- `GFL01` = ABS  
- `GFL02` = PLA Silk
- `GFL04` = TPU
- `GFG01` = PETG
- `GFC00` = PC (Polycarbonate)
- `GFN04` = PA (Nylon)
- `GFS00` = ASA

**Material Variants:**
- `GFL03` = PLA Matte
- `GFL05` = PLA Galaxy  
- `GFL06` = PLA Sparkle
- `GFL07` = PLA Wood
- `GFL08` = PLA Metal
- `GFL09` = PLA Glow
- `GFL10` = PLA Tough
- `GFL11` = PLA-CF (Carbon Fibre)

### Series Code Mapping

**Standard Series:**
- `A00` = Standard/Basic series
- `A01` = Premium series
- `A02` = Specialty series

**Carbon Fibre Variants:**
- `G50` = Carbon Fibre reinforced
- `G51` = Glass Fibre reinforced

**PETG Variants:**
- `G02` = Regular PETG
- `G03` = PETG-CF (Carbon Fibre)

### Color Code Mapping

**Primary Colors:**
- `K0` = Black
- `W0` = White  
- `R0` = Red
- `B0` = Blue
- `G0` = Green
- `Y0` = Yellow
- `P7` = Purple
- `O0` = Orange

**Extended Colors:**
- `G2` = Grey
- `G3` = Light Grey
- `G4` = Dark Grey
- `B2` = Navy Blue
- `B3` = Light Blue
- `R2` = Maroon Red
- `R3` = Pink
- `G5` = Jade White
- `S0` = Silver
- `T0` = Gold/Bronze

**Special Variants:**
- `M0` = Multi-color/Gradient
- `T1` = Translucent
- `M1` = Metallic finish
- `S1` = Silk finish
- `G6` = Glow variants

## Encryption & Security

### Key Derivation System

Bambu Lab uses a **custom key derivation algorithm** based on the tag's hardware UID:

```kotlin
// Simplified key derivation process
fun deriveKeys(tagUid: ByteArray): Pair<ByteArray, ByteArray> {
    val keyA = customHash(tagUid + SALT_A)
    val keyB = customHash(tagUid + SALT_B) 
    return Pair(keyA, keyB)
}
```

**Security Features:**
- **Hardware UID-based keys**: Each tag has unique encryption keys
- **RSA signature protection**: Prevents tag modification/cloning
- **Dual-key system**: Separate keys for different access levels
- **Anti-tampering**: Invalid signatures detected automatically

### Decryption Process

1. **Read hardware UID** from tag
2. **Derive encryption keys** using custom algorithm
3. **Authenticate** with derived keys
4. **Read encrypted blocks** (typically blocks 1-7)
5. **Decrypt data** using AES or similar
6. **Validate integrity** via checksums/signatures

## Data Interpretation

### Product Information Extraction

**From Block 1 Identifier:**
```kotlin
data class ProductInfo(
    val materialId: String,      // "GFL00"
    val seriesCode: String,      // "A00" 
    val colorCode: String,       // "K0"
    val fullIdentifier: String   // "GFL00:A00-K0"
)
```

**Additional Properties (Blocks 2-7):**
- **Material type**: PLA, ABS, PETG, etc.
- **Color information**: Name, hex code, finish type
- **Temperature settings**: Hotend, bed temperatures
- **Production data**: Batch, date, quality metrics
- **Physical properties**: Density, diameter, tolerance

### SKU Resolution Process

1. **Parse identifier** from Block 1
2. **Lookup material** using MaterialID
3. **Validate series** for the material type
4. **Resolve color** within material+series context
5. **Generate SKU** for catalog lookup
6. **Enrich data** with catalog information

## Example Tag Data

### Real World Example

**Hardware UID:** `A1B2C3D4`  
**Tray UID:** `01008023F4A1B2C3`  
**Block 1:** `GFL00:A00-K0`  

**Interpreted As:**
- **Material**: PLA Basic
- **Series**: Standard (A00)
- **Color**: Black (K0)
- **Full Name**: "Bambu PLA Basic - Black"
- **Temperatures**: 220°C hotend, 45°C bed

### Multiple Format Handling

B-Scan supports several identifier formats found in the wild:

**Standard Format:**
```
"GFL00:A00-K0"    → PLA Basic Black
"GFG01:G02-B0"    → PETG Basic Blue  
"GFL04:A00-R0"    → TPU Red
```

**Variant Formats:**
```
"GFL00A00K0"      → Same as GFL00:A00-K0 (no separators)
"GFL00_A00_K0"    → Alternative separator style
"GFL00-A00:K0"    → Reversed separator order
```

## Implementation Notes

### Error Handling

**Common Issues:**
- **Authentication failures**: Wrong keys, damaged tags
- **Partial reads**: Incomplete data blocks
- **Format variations**: Different identifier patterns
- **Legacy tags**: Older firmware versions

**Robust Implementation:**
```kotlin
sealed class RfidReadResult {
    data class Success(val data: TagData) : RfidReadResult()
    data class PartialSuccess(val data: TagData, val warnings: List<String>) : RfidReadResult()
    data class AuthFailure(val reason: String) : RfidReadResult()
    data class FormatError(val rawData: ByteArray) : RfidReadResult()
    object TagNotFound : RfidReadResult()
}
```

### Performance Optimizations

**Key Caching:**
- Cache derived keys by hardware UID
- Avoid re-derivation for same tags
- LRU eviction for memory management

**Data Caching:**
- Cache decrypted tag data by tray UID
- Invalidate on new scans of same reel
- Persist cache across app sessions

### Compatibility Considerations

**Firmware Variations:**
- Early firmware used different block layouts
- Some tags have extended data in higher blocks
- Color codes evolved with new product releases

**Hardware Variations:**
- Different NFC chip manufacturers
- Varying read ranges and performance
- Some phones have better NFC sensitivity

## Testing & Validation

### Real Tag Database

B-Scan includes comprehensive test data:
- **1100+ real RFID tag dumps** in `test-data/rfid-library/`
- **Multiple material types**: PLA, PETG, ABS, ASA, TPU
- **Various colors and finishes** across all material types
- **Production hardware**: Actual tags from purchased reels

### Test Coverage

**Decoder Validation:**
- All known identifier formats
- Edge cases and malformed data  
- Performance under various conditions
- Memory usage patterns

**Integration Testing:**
- Real hardware scanning workflows
- Multi-tag scenarios (2 tags per reel)
- Authentication failure recovery
- Partial data handling

---

**Related Pages:**
- [RFID Formats](RFID-Formats.md) - All supported RFID formats
- [Community Resources](Community-Resources.md) - RFID research databases
- [Development Resources](Development-Resources.md) - Test data and validation tools

*Last updated: 2025-01-30 - Complete Bambu Lab RFID specification*