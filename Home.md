# B-Scan Technical Wiki

Welcome to the B-Scan technical documentation wiki. This contains detailed technical information for developers, researchers, and contributors working with B-Scan's universal inventory management system.

## Quick Navigation

### 🏗️ Architecture & Design
- **[Architecture Overview](Architecture-Overview.md)** - Universal component system, threading, and design patterns
- **[Database & Storage](Database-Storage.md)** - Data persistence, catalog generation, and storage architecture
- **[API Integration](API-Integration.md)** - Component factories, identifier system, and integration patterns

### 🔧 Development
- **[Development Guide](Development-Guide.md)** - Build setup, testing, debugging, and contribution workflow
- **[Implementation Summary](Implementation-Summary.md)** - Complete project implementation overview
- **[Test Data Integration](Test-Data-Integration.md)** - Real RFID test data usage and integration
- **[Cache Design](Cache-Design.md)** - Performance optimisation and caching architecture
- **[Code Patterns](Code-Patterns.md)** - Common implementation patterns and best practices
- **[Threading Architecture](Threading-Architecture.md)** - Dispatcher usage, concurrency, and performance

### 📡 RFID Technical Specifications
- **[RFID Formats](RFID-Formats.md)** - Detailed specifications for supported RFID formats
- **[Bambu Lab RFID](Bambu-Lab-RFID.md)** - Complete Bambu Lab RFID technical details
- **[Generic RFID](Generic-RFID.md)** - Support for custom and generic RFID formats

### 🏛️ Data Architecture
- **[Entity Relationships](Entity-Relationships.md)** - Database schema and data model diagrams
- **[Component System](Component-System.md)** - Hierarchical component architecture details
- **[Identifier System](Identifier-System.md)** - Universal identification method specifications

### 🌐 Community & Research
- **[Community Resources](Community-Resources.md)** - Research databases, tools, and collaboration
- **[RFID Research](RFID-Research.md)** - Community RFID tag databases and research projects
- **[Development Resources](Development-Resources.md)** - Test data, submodules, and validation tools
- **[Security Analysis](Security-Analysis.md)** - Security considerations and defensive analysis

### 📚 Documentation & Wiki Management
- **[Documentation Overview](Documentation-Overview.md)** - Complete documentation structure and guidelines
- **[Wiki Sync](Wiki-Sync.md)** - Bidirectional wiki synchronisation system

## Getting Started

If you're new to B-Scan development:

1. **Start with [Architecture Overview](Architecture-Overview.md)** to understand the universal component system
2. **Review [Development Guide](Development-Guide.md)** for build setup and testing
3. **Check [RFID Formats](RFID-Formats.md)** if working with identification methods
4. **Browse [Community Resources](Community-Resources.md)** for research data and tools

## Key Concepts

### Universal Design Philosophy

B-Scan is built on the principle of **identification-method agnostic inventory management**:

- **Any identification method** can track any component type
- **Hierarchical component relationships** allow complex inventory structures  
- **Runtime catalog generation** supports both official and user-defined product data
- **Plugin architecture** enables easy extension for new identification methods

### Core Architecture

```
Identification Source → Data Extraction → Interpretation → Component Creation → Inventory Management
     (RFID, QR, Manual)      (Format-specific)    (SKU Lookup)    (Factory Pattern)      (Hierarchical)
```

## Contributing to the Wiki

This wiki is maintained alongside the codebase. When contributing:

- **Keep technical accuracy** - All specifications should match implementation
- **Use clear examples** - Include code snippets and practical examples  
- **Cross-reference** - Link related concepts and maintain navigation
- **Update timestamps** - Use ISO 8601 format in frontmatter for all edits

## Technical Support

- **Implementation questions**: Open GitHub issues with `question` label
- **Architecture discussions**: Use GitHub Discussions
- **Bug reports**: Include relevant wiki sections in bug reports
- **Feature requests**: Reference applicable architecture patterns

---

*Last updated: 2025-01-30 - Architecture overview and navigation structure*
