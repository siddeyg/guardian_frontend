# Guardian Frontend - Documentation Index

**Last Updated:** 2025-11-17

This index provides a comprehensive guide to all documentation available for the Guardian Frontend project.

## Quick Start

**New to the project?** Start here:
1. [README.md](README.md) - Project overview and getting started
2. [docs/01-start-here/01-installation-steps.md](docs/01-start-here/01-installation-steps.md) - Setup instructions
3. [claude.md](claude.md) - Quick reference for AI assistants and developers
4. [docs/01-start-here/05-development-tips.md](docs/01-start-here/05-development-tips.md) - Development workflow

## New Documentation (2025-11-17)

### Comprehensive Technical Documentation

1. **[TECHNICAL_OVERVIEW.md](TECHNICAL_OVERVIEW.md)** ⭐ NEW
   - Complete technical overview of the entire system
   - Architecture deep-dive with diagrams and explanations
   - Technology stack detailed analysis
   - Performance optimization strategies
   - Build and deployment processes
   - Recommended for: Tech leads, architects, senior developers

2. **[claude.md](claude.md)** ⭐ NEW
   - AI assistant context and quick reference guide
   - Common tasks and patterns
   - Code navigation help
   - Command reference
   - Recommended for: All developers, AI assistants

3. **[CODE_QUALITY_ANALYSIS.md](CODE_QUALITY_ANALYSIS.md)** ⭐ NEW
   - Comprehensive code quality audit
   - Identified bugs and technical debt
   - Security concerns and recommendations
   - Performance issues
   - Prioritized action items
   - Recommended for: Tech leads, QA engineers, senior developers

4. **[BUGFIX_PATCHES.md](BUGFIX_PATCHES.md)** ⭐ NEW
   - Ready-to-apply bug fixes
   - Code patches with implementation details
   - Testing checklists
   - Rollback plans
   - Recommended for: Developers implementing fixes

5. **[GUARDIAN_FRONTEND_ARTIKEL.md](GUARDIAN_FRONTEND_ARTIKEL.md)** ⭐ NEW
   - 2000-word German technical article
   - Comprehensive project description in German
   - Architecture and technology overview
   - Recommended for: German-speaking stakeholders, international teams

## Official Documentation (docs/)

### 01. Start Here

Essential guides for getting started:

- **[Installation Steps](docs/01-start-here/01-installation-steps.md)**
  - Prerequisites and setup
  - Development environment configuration
  - First-time setup guide

- **[Visual Glossary](docs/01-start-here/02-guardian-visual-glossary.md)**
  - Visual guide to Guardian.com components
  - UI element terminology
  - Page structure overview

- **[How to Deploy](docs/01-start-here/03-how-to-deploy.md)**
  - Deployment process with Riff-Raff
  - Environment promotion (CODE → PROD)
  - Rollback procedures

- **[Troubleshooting](docs/01-start-here/04-troubleshooting.md)**
  - Common issues and solutions
  - Debugging tips
  - Known issues

- **[Development Tips](docs/01-start-here/05-development-tips.md)**
  - Best practices for local development
  - Workflow optimization
  - Tools and utilities

- **[Testing Tips](docs/01-start-here/06-testing-tips.md)**
  - Testing strategies
  - Running tests locally
  - Writing effective tests

- **[FAQs](docs/01-start-here/07-faqs.md)**
  - Frequently asked questions
  - Quick answers to common queries

- **[Incident Handling](docs/01-start-here/08-incidents.md)**
  - Incident response procedures
  - On-call responsibilities
  - Escalation paths

### 02. Architecture

Deep-dive into system design:

- **[Applications Architecture](docs/02-architecture/01-applications-architecture.md)**
  - Multi-application structure explained
  - Routing and request flow
  - Inter-application communication

- **[Fronts Architecture](docs/02-architecture/02-fronts-architecture.md)**
  - Facia system design
  - Pressing mechanism
  - Container and collection structure

- **[Libraries We Use](docs/02-architecture/03-libraries-we-use.md)**
  - Key dependencies
  - Library choices and rationale
  - Version management

- **[Archiving](docs/02-architecture/04-archiving.md)**
  - Content archiving strategy
  - Legacy content handling
  - Redirect management

- **[Architecture Principles for CSS](docs/02-architecture/05-architecture-principles-for-css.md)**
  - CSS organization
  - Naming conventions
  - Responsive design approach

- **[Client-Side Architecture](docs/02-architecture/06-client-side-architecture.md)**
  - Frontend JavaScript architecture
  - Module loading strategy
  - Progressive enhancement

### 03. Dev How-Tos

Step-by-step guides for common tasks:

- **[A/B Testing](docs/03-dev-howtos/01-ab-testing.md)**
  - Creating A/B tests
  - Client-side and server-side testing
  - Test analysis

- **[Deployment](docs/03-dev-howtos/02-deployment.md)**
  - Detailed deployment procedures
  - Pre-deployment checklist
  - Post-deployment verification

- **[Embeds](docs/03-dev-howtos/03-embeds.md)**
  - Creating embeddable content
  - Video and audio embeds
  - Third-party integrations

- **[Inline SVGs](docs/03-dev-howtos/04-inline-svgs.md)**
  - SVG optimization and usage
  - Icon system
  - Sprite generation

- **[Interactives](docs/03-dev-howtos/05-interactives.md)**
  - Building interactive content
  - Data visualization
  - Interactive integration

- **[Repressing Fronts](docs/03-dev-howtos/06-repressing.md)**
  - Manual front repressing
  - Troubleshooting press issues
  - Bulk repressing

- **[Sprite Production](docs/03-dev-howtos/07-sprite-production.md)**
  - Creating SVG sprites
  - Icon management
  - Build process integration

- **[Template Deduping](docs/03-dev-howtos/08-template-deduping.md)**
  - Deduplication logic
  - Content uniqueness rules
  - Configuration

- **[Testing Externally on Localhost](docs/03-dev-howtos/09-testing-externally-on-localhost.md)**
  - ngrok and tunneling
  - External device testing
  - Mobile testing

- **[Testing AMIs in AWS](docs/03-dev-howtos/10-testing-platform.md)**
  - AMI testing procedures
  - Infrastructure testing
  - Platform validation

- **[Access Logs for Localhost](docs/03-dev-howtos/11-access-logs-for-your-localhost.md)**
  - Local logging setup
  - Log analysis
  - Debugging with logs

- **[Update Configuration](docs/03-dev-howtos/12-Update-configuration.md)**
  - Systems Manager Parameter Store
  - Configuration updates
  - Environment-specific config

- **[Override Default Configuration](docs/03-dev-howtos/14-override-default-configuration.md)**
  - Local config overrides
  - Development settings
  - Testing configurations

- **[Updating Test Database](docs/03-dev-howtos/15-updating-test-database.md)**
  - Test data management
  - Database fixtures
  - Data refresh procedures

- **[Working with AMP](docs/03-dev-howtos/16-working-with-amp.md)**
  - Google AMP implementation
  - AMP validation
  - AMP-specific features

- **[Working with Emails](docs/03-dev-howtos/17-working-with-emails.md)**
  - Email template development
  - Testing emails locally
  - Email service integration

- **[Apply Special Report Tone](docs/03-dev-howtos/18-apply-the-special-report-tone.md)**
  - Special report styling
  - Tone application
  - Visual treatments

- **[Tracking Components in Data Lake](docs/03-dev-howtos/19-tracking-components-in-the-data-lake.md)**
  - Analytics tracking
  - Data Lake integration
  - Event tracking

- **[Update Overlay Images](docs/03-dev-howtos/20-update-overlay-images.md)**
  - Social media overlay images
  - Open Graph images
  - Image optimization

- **[Test Reader Revenue Components](docs/03-dev-howtos/21-test-reader-revenue-components.md)**
  - Reader revenue testing
  - Contribution components
  - Subscription testing

- **[Access Preview Locally](docs/03-dev-howtos/22-access-preview-locally.md)**
  - Local preview environment
  - Testing unpublished content
  - Editor preview workflow

- **[Sport Tournaments](docs/03-dev-howtos/23-sport-tournaments.md)**
  - Tournament data handling
  - Fixtures and results
  - Live scores

- **[Pointing to CODE CAPI](docs/03-dev-howtos/24-pointing-to-CODE-CAPI.md)**
  - Content API environment switching
  - Testing with CODE data
  - Local development with CODE

### 04. Quality

Standards and best practices:

- **[Browser Support](docs/04-quality/01-browser-support.md)**
  - Supported browsers
  - Testing matrix
  - Browser-specific fixes

- **[Browser Support Principles](docs/04-quality/02-browser-support-principles.md)**
  - Progressive enhancement philosophy
  - Graceful degradation
  - Feature detection

- **[Accessibility](docs/04-quality/03-accessibility.md)**
  - WCAG 2.1 AA compliance
  - Screen reader testing
  - Keyboard navigation
  - Color contrast

- **[Security](docs/04-quality/04-security.md)**
  - Security best practices
  - Vulnerability reporting
  - Security testing
  - CSP and HTTPS

### 05. Commercial

Advertising and commercial features:

- **[GAM Advertising](docs/05-commercial/01-DFP-Advertising.md)**
  - Google Ad Manager integration
  - Ad slot configuration
  - Moved to commercial-core repo

- **[Commercial Components](docs/05-commercial/02-commercial-components.md)**
  - Commercial content types
  - Hosted content
  - Sponsored content

- **[Commercial JavaScript](docs/05-commercial/03-commercial-javascript.md)**
  - Standalone commercial bundle
  - Ad blocker handling
  - Performance optimization

- **[Non-Refreshable Line Items](docs/05-commercial/04-non-refreshable-line-items.md)**
  - Ad refresh logic
  - Exclusion rules
  - Configuration

### 06. Features and Components

Specific feature documentation:

- **[Trail Images](docs/06-features-and-components/01-trail-images.md)**
  - Image selection logic
  - Aspect ratios
  - Responsive images

- **[Tag Combiners](docs/06-features-and-components/03-tag-combiners.md)**
  - Combining tag pages
  - Multi-tag queries
  - Custom tag logic

### 07. Performance

Performance optimization guides:

- **[Performance Reading List](docs/07-performance/01-performance-reading.md)**
  - Recommended reading
  - Performance resources
  - Best practices references

### 99. Archives

Historical documentation:

- **[Crêpes Recipe](docs/99-archives/crepes.md)**
  - Fun historical artifact
  - Team tradition

- **[Font Loader Route](docs/99-archives/font-loader-route.md)**
  - Legacy font loading
  - Historical context

## Build and Configuration Files

### Build System

- **[build.sbt](build.sbt)** - SBT build definition
- **[package.json](package.json)** - Node.js dependencies
- **[webpack.config.js](webpack.config.js)** - Webpack configuration
- **[tsconfig.json](tsconfig.json)** - TypeScript configuration
- **[makefile](makefile)** - Frontend build orchestration

### Configuration

- **[.editorconfig](.editorconfig)** - Editor configuration
- **[.eslintrc.js](.eslintrc.js)** - ESLint rules
- **[.prettierrc](.prettierrc)** - Prettier configuration
- **[.stylelintrc](.stylelintrc)** - Stylelint rules
- **[riff-raff.yaml](riff-raff.yaml)** - Deployment configuration

### CI/CD

- **[.github/workflows/build.yml](.github/workflows/build.yml)** - Main build workflow
- **[.github/workflows/validate.yml](.github/workflows/validate.yml)** - Validation workflow
- **[.github/workflows/typescript.yml](.github/workflows/typescript.yml)** - TypeScript checks

## Project Structure Reference

```
guardian_frontend/
├── admin/              # Admin tools
├── applications/       # Media applications
├── archive/           # Legacy content
├── article/           # Article rendering
├── commercial/        # Commercial features
├── common/            # Shared library ⭐
│   ├── app/
│   │   ├── ab/            # A/B testing
│   │   ├── commercial/    # Commercial logic
│   │   ├── conf/          # Configuration
│   │   ├── contentapi/    # Content API
│   │   ├── experiments/   # A/B tests
│   │   ├── model/         # Domain models
│   │   ├── navigation/    # Navigation
│   │   ├── services/      # Business logic
│   │   └── views/         # Templates
│   ├── conf/          # Config files
│   └── test/          # Tests
├── discussion/        # Comments system
├── facia/             # Front pages
├── facia-press/       # Pressing service
├── identity/          # User management
├── onward/            # Related content
├── preview/           # Preview environment
├── rss/               # RSS feeds
├── sport/             # Sports features
├── static/            # Frontend assets ⭐
│   ├── src/
│   │   ├── javascripts/   # JavaScript/TypeScript
│   │   ├── stylesheets/   # SCSS
│   │   ├── images/        # Images
│   │   └── inline-svgs/   # SVG icons
│   ├── vendor/        # Third-party JS
│   └── target/        # Compiled assets
├── tools/             # Build tools
├── docs/              # Documentation ⭐
└── project/           # SBT configuration
```

## Documentation by Audience

### For New Developers
1. [README.md](README.md)
2. [claude.md](claude.md)
3. [Installation Steps](docs/01-start-here/01-installation-steps.md)
4. [Development Tips](docs/01-start-here/05-development-tips.md)
5. [Applications Architecture](docs/02-architecture/01-applications-architecture.md)

### For Senior Developers
1. [TECHNICAL_OVERVIEW.md](TECHNICAL_OVERVIEW.md)
2. [CODE_QUALITY_ANALYSIS.md](CODE_QUALITY_ANALYSIS.md)
3. [Client-Side Architecture](docs/02-architecture/06-client-side-architecture.md)
4. [Fronts Architecture](docs/02-architecture/02-fronts-architecture.md)

### For Tech Leads
1. [TECHNICAL_OVERVIEW.md](TECHNICAL_OVERVIEW.md)
2. [CODE_QUALITY_ANALYSIS.md](CODE_QUALITY_ANALYSIS.md)
3. [BUGFIX_PATCHES.md](BUGFIX_PATCHES.md)
4. [How to Deploy](docs/01-start-here/03-how-to-deploy.md)
5. [Incident Handling](docs/01-start-here/08-incidents.md)

### For QA Engineers
1. [Testing Tips](docs/01-start-here/06-testing-tips.md)
2. [CODE_QUALITY_ANALYSIS.md](CODE_QUALITY_ANALYSIS.md)
3. [Browser Support](docs/04-quality/01-browser-support.md)
4. [Accessibility](docs/04-quality/03-accessibility.md)

### For Product Managers
1. [README.md](README.md)
2. [Visual Glossary](docs/01-start-here/02-guardian-visual-glossary.md)
3. [A/B Testing](docs/03-dev-howtos/01-ab-testing.md)
4. [GUARDIAN_FRONTEND_ARTIKEL.md](GUARDIAN_FRONTEND_ARTIKEL.md) (German)

### For DevOps Engineers
1. [How to Deploy](docs/01-start-here/03-how-to-deploy.md)
2. [Deployment](docs/03-dev-howtos/02-deployment.md)
3. [Testing AMIs in AWS](docs/03-dev-howtos/10-testing-platform.md)
4. [Update Configuration](docs/03-dev-howtos/12-Update-configuration.md)

## Documentation Maintenance

### Adding New Documentation

1. Choose the appropriate directory in `docs/`
2. Create markdown file with descriptive name
3. Add title as first line (for TOC generation)
4. Store images in `/images` subfolder
5. Run `./docs/generate-toc.sh` to update table of contents
6. Commit changes

See: [how-to-create-a-doc-file.md](docs/how-to-create-a-doc-file.md)

### Documentation Standards

- **Format:** Markdown (.md)
- **Images:** Store in `/images` subdirectory
- **Links:** Use relative paths
- **Code blocks:** Include language identifier
- **Titles:** First line of every doc file

### Keeping Documentation Current

- Update docs when making significant changes
- Review quarterly for accuracy
- Archive outdated docs to `99-archives/`
- Keep examples working and tested

## External Resources

### Guardian Repositories

- **[Dotcom Rendering](https://github.com/guardian/dotcom-rendering)** - Modern rendering service
- **[Commercial Core](https://github.com/guardian/commercial-core)** - Commercial logic
- **[Content API](https://github.com/guardian/content-api)** - Content service

### Learning Resources

- **[Play Framework Docs](https://www.playframework.com/documentation/latest/Home)** - Play Framework
- **[Scala Docs](https://docs.scala-lang.org/)** - Scala language
- **[TypeScript Handbook](https://www.typescriptlang.org/docs/)** - TypeScript
- **[webpack Docs](https://webpack.js.org/concepts/)** - Webpack bundler

## Getting Help

### Within the Team

- Ask in team Slack channel
- Create GitHub discussion
- Pair programming sessions
- Code review feedback

### Documentation Issues

- Report gaps or errors via GitHub issues
- Submit improvements via pull request
- Update docs when fixing bugs
- Ask questions to clarify unclear docs

## Document Status Key

- ⭐ **NEW** - Created 2025-11-17
- 📝 **Updated** - Recently revised
- 🗄️ **Archived** - Historical reference
- ⚠️ **Deprecated** - To be removed

---

**Index Version:** 1.0
**Last Updated:** 2025-11-17
**Maintained By:** Development Team

For questions about this documentation, consult the team or refer to [docs/README.md](docs/README.md).
