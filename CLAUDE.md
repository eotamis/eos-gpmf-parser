# CLAUDE.md - AI Assistant Guide for GPMF-Parser

## Project Overview

This is the **GPMF-Parser** library - an open-source parser for GoPro Metadata Format (GPMF), a structured storage format for high-frequency periodic sensor data within MP4/MOV video files. Originally developed by GoPro Inc., it's designed to be lightweight in computation, memory, and storage bandwidth for embedded action cameras.

**Key characteristics:**
- Pure C library with no external dependencies
- Modified KLV (Key-Length-Value) structure with 32-bit alignment
- Big-endian data storage
- Supports nested structures for metadata and telemetry
- Used in GoPro cameras (HERO5 onwards) and compatible devices

**License:** Dual-licensed under Apache 2.0 and MIT (user's choice)

**Current version:** 2.2.3 (parser)

## Codebase Structure

```
eos-gpmf-parser/
├── Core Library (root)
│   ├── GPMF_parser.c/h     # Main parser implementation (~1500 lines)
│   ├── GPMF_common.h       # Common types, constants, error codes
│   ├── GPMF_utils.c/h      # Utility functions, sample rate calculation
│   └── GPMF_bitstream.h    # Huffman compression definitions
│
├── demo/                    # Demo application
│   ├── GPMF_demo.c         # Main demo with CLI options
│   ├── GPMF_print.c        # Pretty-printing utilities
│   ├── GPMF_mp4reader.c/h  # Minimal MP4 file parser
│   └── makefile            # Direct gcc build
│
├── samples/                 # Test MP4 files from various GoPro cameras
│   └── *.mp4, *.raw        # HERO5-8, Fusion, Karma, MAX samples
│
├── docs/                    # Extended documentation and graphics
│
├── CMakeLists.txt          # Primary CMake build
├── Dockerfile              # Docker container build
└── run.sh                  # Docker entrypoint
```

## Key Files Reference

| File | Purpose | Key Functions |
|------|---------|---------------|
| `GPMF_parser.c` | Core parser engine | `GPMF_Init()`, `GPMF_Next()`, `GPMF_FindNext()`, `GPMF_Key()`, `GPMF_Type()`, `GPMF_ScaledData()` |
| `GPMF_common.h` | Error codes, types, FourCC keys | `GPMF_ERROR` enum, `GPMF_SampleType`, byte-swap macros |
| `GPMF_utils.c` | MP4 integration utilities | `GetGPMFSampleRate()` |
| `GPMF_mp4reader.c` | MP4 file parsing | Locates GPMF track, extracts payloads |
| `GPMF_demo.c` | Demo application | CLI interface, example usage patterns |

## Build System

### CMake (Primary)

```bash
# Configure and build
mkdir build && cd build
cmake ..
make

# Install (optional)
make install
```

**Targets:**
- `GPMF_PARSER_BIN` - Executable (`gpmfdemo`)
- `GPMF_PARSER_LIB` - Static library (`libgpmf-parser.a`)

### Make (Alternative - for quick builds)

```bash
cd demo
make
./gpmfdemo ../samples/hero8.mp4
```

### Docker

```bash
# Using pre-built image
docker run --rm -v /path/to/files:/input runsascoded/gpmf-parser

# Build locally
docker build -t gpmf-parser .
docker run --rm gpmf-parser
```

## Development Workflows

### Running the Demo

```bash
# Basic usage
./gpmfdemo <file.mp4>

# Common options
-a    # Show all payloads
-g    # Show GPMF structure
-s    # Show scaled sensor data
-c    # Show computed sample rates
-v    # Show video framerate
-f XXXX  # Filter specific FourCC key
```

### Testing

No formal test framework - testing is done via:
1. Demo application with real sample files
2. Fuzzing options (`-F`, `-M`, `-G` flags)
3. Address Sanitizer builds (ASAN)

```bash
# Test with sample files
./gpmfdemo ../samples/hero8.mp4 -g
./gpmfdemo ../samples/Fusion.mp4 -s

# Build with sanitizer (demo/makefile)
make ASAN=1
```

### Common Development Tasks

1. **Add new FourCC key support**: Edit `GPMF_common.h` to add key definition, update parser logic in `GPMF_parser.c`

2. **Add new camera metadata**: Update README.md documentation tables

3. **Modify MP4 reading**: Edit `demo/GPMF_mp4reader.c`

4. **Change output formatting**: Edit `demo/GPMF_print.c`

## Code Conventions

### Naming

- **Functions**: `GPMF_` prefix with CamelCase (e.g., `GPMF_FindNext`, `GPMF_ScaledData`)
- **Constants/Macros**: UPPERCASE (e.g., `GPMF_NEST_LIMIT`, `BYTESWAP32`)
- **Structs**: CamelCase with typedef (e.g., `GPMF_stream`, `mp4object`)
- **Variables**: snake_case (e.g., `buffer_size_longs`, `device_count`)

### Error Handling Pattern

```c
GPMF_ERR status;
if (GPMF_OK == GPMF_Init(&gs_stream, buffer, size)) {
    do {
        // Process data
    } while (GPMF_OK == GPMF_Next(&gs_stream, GPMF_RECURSE_LEVELS));
}
```

- Return `GPMF_ERR` enum values
- Constant on left side of comparison (`GPMF_OK ==`)
- Use do-while for iteration

### Data Access Pattern

```c
uint32_t key = GPMF_Key(&gs_stream);
char type = GPMF_Type(&gs_stream);
uint32_t samples = GPMF_Repeat(&gs_stream);
void *data = GPMF_RawData(&gs_stream);
```

State-based parsing - query current element via stream pointer.

### FourCC Handling

```c
// Use STR2FOURCC macro
switch(GPMF_Key(&gs_stream)) {
    case STR2FOURCC("ACCL"):  // Accelerometer
    case STR2FOURCC("GYRO"):  // Gyroscope
    case STR2FOURCC("GPS5"):  // GPS data
}
```

### Memory Management

- Handle-based resource management for compression
- Caller manages `GPMF_stream` structures
- No direct malloc/free in public API

## Important Technical Details

### GPMF Data Types

| Type | Description | Size |
|------|-------------|------|
| `b` | int8_t | 1 |
| `B` | uint8_t | 1 |
| `s` | int16_t | 2 |
| `S` | uint16_t | 2 |
| `l` | int32_t | 4 |
| `L` | uint32_t | 4 |
| `f` | float | 4 |
| `d` | double | 8 |
| `c` | char (ASCII) | 1 |
| `U` | UTC date/time | 16 |
| `?` | complex/nested | varies |

### Reserved FourCC Keys

- `DEVC` - Device container
- `DVID` - Device ID
- `DVNM` - Device name
- `STRM` - Stream container
- `SCAL` - Scale factor
- `SIUN` - SI unit string
- `UNIT` - Display unit
- `TYPE` - Complex type definition
- `TSMP` - Total samples

### Endianness

All data is stored big-endian. Use provided macros:
```c
BYTESWAP16(value)
BYTESWAP32(value)
BYTESWAP64(value)
```

## Common AI Assistant Tasks

### Understanding Code Flow

1. Start with `GPMF_demo.c` for usage patterns
2. Trace into `GPMF_parser.c` for parsing logic
3. Check `GPMF_common.h` for type definitions

### Making Changes

1. **Adding sensor support**: Modify `GPMF_parser.c` and potentially `GPMF_print.c`
2. **Fixing parsing bugs**: Focus on `GPMF_parser.c`
3. **MP4 extraction issues**: Check `GPMF_mp4reader.c`
4. **Documentation updates**: Edit `README.md` or `docs/README.md`

### Testing Changes

1. Build using CMake or Make
2. Run against sample files in `samples/`
3. Use `-g` flag to view structure
4. Use `-s` flag to verify scaled data output
5. Consider Address Sanitizer build for memory issues

### Code Review Checklist

- [ ] Consistent naming conventions (GPMF_ prefix)
- [ ] Proper error handling with GPMF_ERR
- [ ] Big-endian data handling with byte-swap macros
- [ ] No memory leaks (check alloc/free pairs)
- [ ] 32-bit alignment maintained for GPMF structures
- [ ] Documentation updated for new features

## Platform Support

- **Linux**: Ubuntu 16.04+, GCC 5.4+
- **macOS**: High Sierra+, XCode 8-9
- **Windows**: Visual Studio 2015+

## Resources

- Main README: Comprehensive GPMF format specification
- `docs/README.md`: Extended documentation with diagrams
- `samples/SAMPLES.md`: Test file descriptions
- `CONTRIBUTING.md`: Contribution guidelines

## Git Workflow

Current branch: `claude/add-claude-documentation-01KdvcTyURAmbCRdUkxSqcBd`

When committing:
- Use descriptive commit messages
- Follow existing commit style (see git log)
- Test changes with sample files before pushing
