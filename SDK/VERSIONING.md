# SDK Versioning

## Version Scheme

AnalytiX SDKs follow [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

## Current Versions

- **JavaScript SDK**: `0.1.0` (pre-release, testnet)
- **Python SDK**: `0.1.0` (pre-release, testnet)
- **Rust SDK**: `0.1.0` (pre-release, testnet)

## API Version Compatibility

The AnalytiX API uses URL versioning:

- `v1` - Current stable version
- Future versions will be `v2`, `v3`, etc.

SDKs are compatible with the API version they target. SDK updates maintain backward compatibility within the same major version.

### API Version Compatibility Matrix

| SDK Version | API Version | Status |
|-------------|-------------|--------|
| 0.1.x | v1 | Supported |
| 1.x.x | v1 | Supported (when released) |
| 2.x.x | v2 | Future |

## Breaking Changes

Breaking changes will only occur in major version updates. Breaking changes include:

- Removing public methods or properties
- Changing method signatures
- Removing support for API versions
- Changing default behavior in incompatible ways

### Breaking Changes Policy

1. **Deprecation Period**: Features are deprecated for at least 6 months before removal
2. **Migration Guides**: Detailed migration guides provided for major versions
3. **Announcements**: Breaking changes announced 3 months in advance

## Migration Guides

### JavaScript SDK

#### From 0.1.x to 1.0.0 (Future)

[Migration guide will be provided when 1.0.0 is released]

### Python SDK

#### From 0.1.x to 1.0.0 (Future)

[Migration guide will be provided when 1.0.0 is released]

### Rust SDK

#### From 0.1.x to 1.0.0 (Future)

[Migration guide will be provided when 1.0.0 is released]

## Deprecation Policy

### Deprecation Timeline

1. **Announcement**: Feature marked as deprecated in changelog
2. **Warning Period**: 6 months with deprecation warnings
3. **Removal**: Feature removed in next major version

### Deprecation Warnings

SDKs will log warnings when deprecated features are used:

```javascript
// JavaScript SDK
console.warn('analytix: Method X is deprecated and will be removed in v2.0.0. Use Y instead.');
```

## Changelog

Changelogs are maintained for each SDK:

- **JavaScript**: [GitHub Releases](https://github.com/analytix/sdk-js/releases)
- **Python**: [GitHub Releases](https://github.com/analytix/sdk-python/releases)
- **Rust**: [GitHub Releases](https://github.com/analytix/sdk-rust/releases)

## Support

### Version Support

- **Current Version**: Full support
- **Previous Major Version**: Security updates only (6 months)
- **Older Versions**: No support

### Getting Help

- **Documentation**: Check SDK-specific documentation
- **GitHub Issues**: Report bugs and request features
- **Discord**: Community support
- **Email**: support@analytix.io for enterprise support

