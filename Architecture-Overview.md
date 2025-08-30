# Architecture Overview

B-Scan implements a universal inventory management system designed to be completely identification-method agnostic. The architecture supports any combination of RFID/NFC, QR codes, barcodes, manual entry, or custom identification methods.

## Core Design Principles

### Universal Design Philosophy

**CRITICAL**: B-Scan must **NEVER be coupled to filament-specific or Bambu-specific functionality**. The system is designed as a general-purpose inventory platform where RFID filament scanning is just one example use case.

- **Domain-Agnostic**: No hardcoded assumptions about industries, component types, or use cases
- **User-Extensible**: All categorisation systems support user-defined extensions
- **Plugin Architecture**: Core features accessible through interfaces, not concrete implementations
- **Configuration-Driven**: Behaviour controlled by user settings, not hardcoded logic

### Threading Architecture

**⚠️ CRITICAL: Never block main thread** - Use proper dispatchers to prevent ANR:

```kotlin
// CORRECT: Background operations
viewModelScope.launch(Dispatchers.IO) {
    val identificationData = identificationManager.processSource(source)
    val components = componentFactory.createFromIdentification(identificationData)
    
    withContext(Dispatchers.Main) {
        _scanState.value = ScanState.Success(components)
    }
}
```

**Thread Usage**:
- **Dispatchers.IO**: File operations, database queries, SharedPreferences, network calls
- **Dispatchers.Default**: CPU-intensive work (cryptography, data parsing, image processing)
- **Dispatchers.Main**: UI updates only

**Common Threading Violations to Avoid**:
- RFID tag processing, QR code parsing, barcode decoding: Must be off main thread
- File export/import operations: Use Dispatchers.IO
- Component hierarchy calculations: Use Dispatchers.Default
- Camera operations: Use appropriate dispatcher based on processing complexity

## Universal Component System

### Hierarchical Component Architecture

B-Scan uses a **hierarchical component system** where everything is represented as a `Component`:

- **Component**: Universal model for any trackable inventory item
- **Hierarchical Relationships**: Components can contain other components (parent-child relationships)  
- **Sibling Groupings**: Multiple components can share the same parent
- **Flexible Categories**: `filament`, `rfid-tag`, `core`, `spool`, `nozzle`, `hotend`, `build-plate`, `resin`, `printer`, `tool`, `consumable`, `custom`, etc.
- **Inventory Items**: Root components with unique identifiers become trackable inventory items
- **Universal Identifier System**: Components support multiple identifier types per item
- **Fungible Component Support**: Track bulk/non-unique items with discrete or continuous quantities

### Component Creation Flow

```mermaid
graph TD
    A[Identification Source] --> B[TagDetector]
    B --> C[Format-Specific Interpreter]
    C --> D[SKU Lookup]
    D --> E[Component Factory]
    E --> F[Component Hierarchy]
    F --> G[Inventory Management]
    
    B --> H[Bambu RFID]
    B --> I[Creality RFID] 
    B --> J[QR Code]
    B --> K[Barcode]
    B --> L[Manual Entry]
    
    H --> M[BambuComponentFactory]
    I --> N[CrealityComponentFactory]
    J --> O[GenericComponentFactory]
    K --> O
    L --> O
    
    style A fill:#e1f5fe
    style G fill:#f3e5f5
```

### Data Flow Architecture

1. **Source Detection**: `TagDetector` identifies identification method (Bambu RFID, Creality RFID, QR code, barcode, manual entry)
2. **Data Extraction**: Format-specific handlers extract identification data
3. **Data Storage**: Raw identification data stored (encrypted for RFID, plain for others)
4. **Interpretation**: Appropriate interpreter converts raw data to structured information
5. **SKU Lookup**: Use identification data to find catalog entry for component template
6. **Component Creation**: Format-specific `ComponentFactory` creates hierarchical components
7. **Stock Tracking**: Link component instance to catalog SKU for inventory aggregation
8. **Integration**: `MassCalculationService` integrates BLE scale readings where applicable
9. **State Management**: `MainViewModel` emits `StateFlow` updates
10. **UI Updates**: Compose UI reactively updates from state changes

## Universal Identifier System

B-Scan supports any identification method through the `ComponentIdentifier` system:

### Identifier Types

- **RFID_HARDWARE**: Built-in NFC/RFID chip identifiers (authentication)
- **CONSUMABLE_UNIT**: Batch or unit identifiers (tracking consumables like filament tray UIDs)
- **QR**: Quick Response code data
- **BARCODE**: Traditional 1D barcode data
- **SERIAL_NUMBER**: Handwritten or typed serial numbers
- **SKU**: Direct catalog stock keeping unit references
- **BATCH_NUMBER**: Production batch tracking
- **MODEL_NUMBER**: Equipment model identification
- **CUSTOM**: User-defined identifier types

### Identifier Purposes

- **AUTHENTICATION**: Verify authenticity (e.g., RFID security)
- **TRACKING**: Monitor usage and location changes
- **LOOKUP**: Reference catalog information
- **DISPLAY**: Human-readable labels
- **LINKING**: Connect related components

### Component Factory Pattern

Different identification methods use specialised component creation strategies:

- **BambuComponentFactory**: Creates tray component + sibling components (RFID tags, filament, core)
- **CrealityComponentFactory**: Creates single independent components from RFID data
- **OpenTagComponentFactory**: User-configurable component creation from custom tags
- **GenericComponentFactory**: Fallback for unknown identification sources

## Example Component Hierarchies

### Bambu Filament Reel (RFID identification)
```
Tray Component (uniqueId: "01008023..." [consumable unit ID])
├── RFID Tag Component #1 (uniqueId: "A1B2C3D4" [hardware UID])
├── RFID Tag Component #2 (uniqueId: "E5F6A7B8" [hardware UID])  
├── Filament Component (category: "filament", variable mass)
├── Core Component (category: "core", 33g)
└── Spool Component (category: "spool", 212g)
```

### 3D Printer Tool (Mixed identification)
```
Printer Component (uniqueId: "BAMBU_X1C_001" [serial number])
├── QR Code Identifier (maintenance schedule)
├── Barcode Identifier (asset tracking)
└── Manual ID (workshop label)
```

### Fastener Stock (Fungible/Quantity-based)
```
Fastener Stock Component (sku: "SCREW-M3x8-BHCS" [catalog reference])
├── Current Stock: 147 units (discrete quantity)
├── Location: "Hardware Bin A-12"
├── Reorder Level: 25 units
└── Last Restocked: 2025-01-15
```

## Package Architecture

```
com.bscan/
├── MainActivity.kt, MainViewModel.kt          # Core app entry and state management
├── cache/                                     # Performance optimisation layer
│   ├── CachedBambuKeyDerivation.kt          # RFID key derivation caching
│   ├── DerivedKeyCache.kt                   # Cryptographic key caching
│   └── TagDataCache.kt                      # Tag parsing result caching
├── detector/                                  # Universal identification detection
│   └── TagDetector.kt                        # Format detection (RFID, QR, Barcode, etc.)
├── interpreter/                               # Data interpretation engines
│   ├── TagInterpreter.kt                     # Generic identification processing interface
│   ├── BambuFormatInterpreter.kt             # Bambu RFID interpretation
│   ├── CrealityFormatInterpreter.kt          # Creality RFID support
│   └── OpenTagInterpreter.kt                 # User-configurable format support
├── model/                                     # Universal data models
│   ├── Component.kt                          # Universal hierarchical component model
│   ├── ComponentIdentifier.kt                # Multi-type identifier system
│   ├── CatalogData.kt                        # Product catalog structures
│   └── ScanData.kt                          # Raw identification data storage
├── service/                                   # Component creation and business logic
│   ├── ComponentFactory.kt                  # Abstract factory for component creation
│   ├── BambuComponentFactory.kt             # Bambu RFID component creation
│   ├── CrealityComponentFactory.kt          # Creality RFID component creation  
│   ├── OpenTagComponentFactory.kt           # OpenTag component creation
│   ├── GenericComponentFactory.kt           # Generic/manual component creation
│   ├── ComponentGroupingService.kt          # Component relationship management
│   ├── MassInferenceService.kt              # Mass calculation and inference
│   └── ProductLookupService.kt              # Catalog SKU resolution
├── repository/                                # Data persistence layer
│   ├── ComponentRepository.kt                # Hierarchical component management
│   ├── CatalogRepository.kt                  # Product catalog access (runtime generation)
│   ├── ScanHistoryRepository.kt              # Identification data storage
│   ├── UserDataRepository.kt                 # User settings persistence
│   ├── UnifiedDataAccess.kt                 # Unified repository interface
│   └── InventoryDiagnostics.kt              # Debugging and analysis tools
├── debug/                                     # Development and troubleshooting
│   ├── DebugDataCollector.kt                # System diagnostics collection
│   └── BedTemperatureDebugHelper.kt         # Temperature setting analysis
├── nfc/                                       # RFID/NFC hardware interface
│   ├── NfcManager.kt                         # Core NFC tag reading
│   └── BambuKeyDerivation.kt                # Bambu-specific encryption
├── ble/                                       # Bluetooth scales integration
│   ├── BleScalesManager.kt                   # BLE device management
│   └── [ScaleController implementations]     # Protocol-specific controllers
├── update/                                    # Automatic update system
│   ├── GitHubUpdateService.kt               # Update detection and download
│   └── UpdateDownloadService.kt             # Background download management
├── ui/components/                             # Reusable UI components
│   ├── inventory/InventoryComponentsCard.kt  # Universal inventory management UI
│   ├── weight/FilamentStatusCard.kt          # Weight tracking UI (for applicable items)
│   └── scanning/ScanStateComponents.kt       # Universal scanning progress UI
└── ui/screens/                                # Main application screens
    ├── HomeScreen.kt                         # Main dashboard
    ├── InventoryScreen.kt                    # Universal component inventory
    └── ComponentsScreen.kt                   # Component management
```

## Visual Effects System

B-Scan includes sophisticated visual representation:

- **Material Shape Detection**: Each material type has distinct geometry (PLA=circle, ABS=hexagon, PETG=octagon)
- **Finish Effects**: Automatic silk shimmer, matte stippling, translucent backgrounds  
- **Universal Application**: Shape system can be extended to any component category
- **Component-Specific UI**: Different UI treatments for different component types

## Performance Considerations

### Caching Architecture

- **Key Derivation Caching**: RFID cryptographic operations cached for performance
- **Tag Data Caching**: Parsed identification data cached to avoid reprocessing
- **Component Creation Caching**: Factory results cached for identical inputs

### Memory Management

- **Lazy Loading**: Components loaded on-demand for large inventories
- **Reference Counting**: Automatic cleanup of unused component hierarchies
- **State Preservation**: Critical UI state maintained through configuration changes

---

**Related Pages:**
- [Component System](Component-System.md) - Detailed component architecture
- [Threading Architecture](Threading-Architecture.md) - Detailed threading patterns
- [Database & Storage](Database-Storage.md) - Data persistence architecture

*Last updated: 2025-01-30 - Universal architecture and threading details*