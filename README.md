# Banking Account Module

This module provides account management functionality for the banking system.

## Overview

The `banking-account` module provides:
- **Account Domain Model**: Represents bank accounts with balance, customer, and account type
- **Account Service**: Service layer for managing accounts (create, retrieve, activate/deactivate)

## Dependencies

This module depends on:
- `banking-core` (version 1.0.0) - for domain models (`Money`, `AccountType`) and exceptions

## Module Structure

```
banking-account/
├── src/
│   ├── main/java/com/banking/account/
│   │   ├── domain/
│   │   │   └── Account.java
│   │   └── service/
│   │       └── AccountService.java
│   └── test/java/com/banking/account/
│       ├── domain/
│       │   └── AccountTest.java
│       └── service/
│           └── AccountServiceTest.java
├── pom.xml
└── README.md
```

## Building

**Prerequisites**: `banking-core` must be built and installed first.

```bash
# Build and install banking-core first
cd ../banking-core
mvn clean install

# Then build banking-account
cd ../banking-account
mvn clean install
```

## Testing

```bash
mvn test
```

## Usage

Other modules depend on this module by adding it as a Maven dependency:

```xml
<dependency>
    <groupId>com.banking</groupId>
    <artifactId>banking-account</artifactId>
    <version>1.0.0</version>
</dependency>
```

**Note**: When using this module in a separate repository, ensure both `banking-core` and `banking-account` are built and installed to your local Maven repository (or a Maven repository manager) before other modules can use them.

## Version

Current version: **1.0.0**

