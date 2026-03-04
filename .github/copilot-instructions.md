# Secor - Kafka to Cloud Storage Exporter

Secor is a distributed Kafka consumer service that persists logs to cloud storage (S3, GCS, Azure Blob, Swift) with strong consistency guarantees and fault tolerance.

## Build and Test Commands

### Maven Profiles
```bash
# Default build (kafka-0.10.2.0 profile)
mvn package

# Use Kafka 2.0.0 profile for newer features
mvn -Pkafka-2.0.0 package

# Build with specific profile
mvn package -P kafka-0.10.2.0 -Dmaven.javadoc.skip=true
```

### Makefile Commands
```bash
# Build without tests
make build

# Run unit tests only
make unit

# Run integration tests (requires build first)
make integration

# Run all tests (build + unit + integration)
make test

# Clean build artifacts
make clean

# Docker-based testing
make docker_test
```

### Running Single Tests
```bash
# Run specific test class
mvn test -Dtest=ClassName

# Run specific test method
mvn test -Dtest=ClassName#methodName

# Run tests in specific package
mvn test -Dtest=com.pinterest.secor.parser.**
```

## Architecture Overview

### Core Components

**Consumer Groups**: Secor runs as consumer groups where each group implements specific logic:
- **Backup Group**: Persists raw Kafka messages without parsing
- **Partition Group**: Parses messages to extract partition names and organizes files by date/time

**Key Modules**:
- `consumer/`: Kafka message consumption and offset management
- `parser/`: Message parsing logic for different formats (JSON, Avro, Protobuf, etc.)
- `uploader/`: Cloud storage upload implementations (S3, GCS, Azure, Swift)
- `writer/`: File writing with compression support
- `monitoring/`: Metrics and alerting (Ostrich, Micrometer, OpenTSDB)

### Message Flow
1. **ConsumerMain** starts consumer threads per Kafka partition
2. **MessageParser** extracts partition information from messages
3. **LogFilePath** determines output file structure
4. **FileWriter** buffers messages locally
5. **Uploader** commits files to cloud storage when policies are met
6. **OffsetTracker** manages Kafka offset commits

### Configuration Architecture

Configuration uses layered property files:
- `secor.common.properties` - shared across all environments
- `secor.{env}.properties` - environment-specific (prod/dev/test)
- `secor.{env}.{mode}.properties` - mode-specific (partition/backup)

Priority: mode-specific > environment > common

## Key Conventions

### Package Structure
- `com.pinterest.secor.main`: Entry points (ConsumerMain, ProgressMonitorMain)
- `com.pinterest.secor.consumer`: Kafka consumption logic
- `com.pinterest.secor.parser`: Message parsing for different formats
- `com.pinterest.secor.uploader`: Cloud storage implementations
- `com.pinterest.secor.io`: File I/O and compression
- `com.pinterest.secor.util`: Utilities and configuration management

### Configuration Patterns
- All config keys use dot notation: `secor.kafka.topic_filter`
- Storage-specific prefixes: `secor.s3.*`, `secor.gs.*`, `secor.azure.*`
- Parser configuration: `secor.message.parser.class`
- Upload policies: `secor.max.file.size.bytes`, `secor.max.file.age.seconds`

### File Naming Conventions
- Configuration files: `secor.{environment}.{mode}.properties`
- Test files: `*Test.java` for unit tests, `*IT.java` for integration tests
- Parser implementations: `*MessageParser.java`
- Uploader implementations: `*Uploader.java`

### Error Handling Patterns
- **Retriable exceptions**: Network timeouts, temporary cloud storage issues
- **Non-retriable exceptions**: Parsing errors, configuration issues
- **Offset management**: Only commit offsets after successful upload to ensure no data loss

### Testing Conventions
- Unit tests use mocked dependencies
- Integration tests use embedded services (Kafka, LocalStack)
- Test configurations in `src/test/config/`
- Docker-based testing for different environments

### Deployment Modes
- **Partition mode**: Groups messages by extracted timestamps/partitions
- **Backup mode**: Simple offset-based backup without parsing
- **Groups**: Multiple consumer groups can run simultaneously with different logic

### Custom Extensions
- **Message Parsers**: Implement `MessageParser` interface for new formats
- **Uploaders**: Implement `Uploader` interface for new storage backends
- **Transformers**: Implement `MessageTransformer` for message modification
- **File Writers**: Extend `FileWriter` for custom output formats