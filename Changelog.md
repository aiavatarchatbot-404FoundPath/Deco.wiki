# Changelog

A comprehensive record of all notable changes to Deco, organized chronologically by release version.

## How to Read This Changelog

This changelog follows semantic versioning (MAJOR.MINOR.PATCH) and uses the following structure:

- **Features**: New functionality added to the project
- **Improvements**: Enhancements to existing features
- **Bug Fixes**: Corrections to defects and issues
- **Breaking Changes**: Changes that may break backward compatibility
- **Deprecations**: Features marked for removal in future versions
- **Migration Notes**: Step-by-step guidance for upgrading

### Version Format
Each release entry includes:
- Version number and release date
- Category-organized changes
- Links to related documentation
- Migration guides for major updates

### Related Documentation
- [[Release Notes]] - High-level summaries and announcements
- [[Migration Guide]] - Comprehensive upgrade instructions
- [[Breaking Changes]] - Detailed compatibility information

---

## Version 2.1.0 (2025-10-05)

### Features
- Added real-time collaboration support for multi-user editing
- Introduced plugin system for extensibility
- Added dark mode theme option
- New export formats: PDF, DOCX, and ODT
- Implemented auto-save functionality

### Improvements
- Enhanced rendering performance by 40%
- Improved search indexing speed
- Optimized memory usage for large documents
- Better error messages with actionable suggestions
- Enhanced accessibility with ARIA labels

### Bug Fixes
- Fixed memory leak in document preview
- Resolved race condition in file synchronization
- Corrected Unicode handling in export functions
- Fixed CSS specificity issues in custom themes
- Resolved edge case in markdown parser

### Deprecations
- Legacy API endpoints (will be removed in v3.0.0)
- Old configuration file format (migration automatic)

### Migration Notes
No breaking changes. Upgrade is seamless. See [[Release Notes#v2.1.0]] for details.

---

## Version 2.0.0 (2025-09-15)

### Features
- Complete UI redesign with modern interface
- REST API v2 with GraphQL support
- Webhook system for external integrations
- Advanced search with filters and operators
- Team workspaces and permissions

### Improvements
- 3x faster page load times
- Reduced bundle size by 50%
- Enhanced mobile responsiveness
- Improved documentation with interactive examples
- Better TypeScript type definitions

### Bug Fixes
- Fixed authentication token refresh issue
- Resolved CORS configuration problems
- Corrected timezone handling in timestamps
- Fixed nested list rendering bug
- Resolved image upload size validation

### Breaking Changes
⚠️ **Important**: This is a major version with breaking changes

1. **API Changes**: REST API v1 endpoints deprecated (see [[Migration Guide#API-v2]])
2. **Configuration**: New config file format required (auto-migration available)
3. **Database Schema**: Schema updates required (run migration script)
4. **Plugin API**: Plugin interface redesigned (see [[Plugin Development Guide]])

### Deprecations
- REST API v1 (removed in this version)
- jQuery dependency (replaced with vanilla JS)
- Old theme engine (use new theme system)

### Migration Notes
**Required Actions:**
1. Back up your data before upgrading
2. Run migration script: `npm run migrate`
3. Update configuration file (automatic tool available)
4. Update custom plugins to use new API
5. Test thoroughly in staging environment

Detailed instructions: [[Migration Guide#v1-to-v2]]

---

## Version 1.9.2 (2025-08-20)

### Bug Fixes
- Fixed critical security vulnerability (CVE-2025-XXXX)
- Resolved data corruption issue in edge cases
- Fixed XSS vulnerability in user input handling
- Corrected memory leak in WebSocket connections

### Security
- Updated dependencies to patch security vulnerabilities
- Enhanced input sanitization
- Improved authentication token security

### Migration Notes
**Security Update - Immediate upgrade recommended**
No breaking changes. Apply patch immediately.

---

## Version 1.9.1 (2025-07-30)

### Bug Fixes
- Fixed regression in file upload functionality
- Resolved CSS rendering issue in Safari
- Corrected date formatting in exports
- Fixed notification delivery delays

### Improvements
- Better error logging for debugging
- Improved cache invalidation strategy

---

## Version 1.9.0 (2025-07-10)

### Features
- Added keyboard shortcuts customization
- Implemented code syntax highlighting for 50+ languages
- New notification system
- Added activity timeline
- Export to Markdown with metadata

### Improvements
- Enhanced editor performance
- Better drag-and-drop support
- Improved undo/redo functionality
- Enhanced mobile touch gestures

### Bug Fixes
- Fixed scroll position restoration
- Resolved table editing issues
- Corrected image alignment in RTL languages

### Deprecations
- Old notification API (use new system)

---

## Version 1.8.0 (2025-06-05)

### Features
- Added multi-language support (i18n)
- Implemented version control for documents
- Added comment threads on documents
- New analytics dashboard

### Improvements
- Enhanced search relevance algorithms
- Better offline support with service workers
- Improved error recovery mechanisms

### Bug Fixes
- Fixed concurrent editing conflicts
- Resolved image caching issues
- Corrected permission inheritance bugs

---

## Version 1.7.0 (2025-05-01)

### Features
- Added template system
- Implemented bulk operations
- New admin panel
- Added audit logging

### Improvements
- Enhanced security measures
- Better database query optimization
- Improved backup and restore functionality

### Bug Fixes
- Fixed data migration issues
- Resolved email notification formatting
- Corrected time zone conversion bugs

---

## Version 1.6.0 (2025-04-01)

### Features
- Initial plugin support (experimental)
- Added custom fields
- Implemented tagging system

### Improvements
- Performance optimizations
- Enhanced UI responsiveness

### Bug Fixes
- Various stability improvements
- Fixed minor rendering issues

---

## Version 1.5.0 (2025-03-01)

### Features
- Added user profiles
- Implemented file attachments
- New search functionality

### Improvements
- Better mobile experience
- Enhanced navigation

### Bug Fixes
- Fixed authentication issues
- Resolved various UI bugs

---

## Version 1.0.0 (2025-01-15)

### Features
- Initial stable release
- Core editing functionality
- Basic user management
- Document organization
- Simple search

### Migration Notes
First stable release. Welcome to Deco!

---

## Beta Releases (2024)

For historical beta release information, see [[Beta Changelog]].

---

## Upcoming Changes

For planned features and upcoming changes, see:
- [[Roadmap]] - Future development plans
- [[Feature Requests]] - Community-driven features
- [[Release Notes]] - Detailed release announcements

---

## Contributing to Changelog

When contributing changes:
1. Update this changelog with your changes
2. Follow the established format
3. Link to relevant issues and PRs
4. Include migration notes for breaking changes
5. Categorize changes appropriately

See [[Contributing Guidelines]] for more information.

---

**Last Updated**: October 11, 2025