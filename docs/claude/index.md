# Guardian Frontend Documentation Index

**Documentation Created By:** Claude AI Analysis
**Date:** November 16, 2025
**Version:** 1.0

---

## Quick Navigation

- **[Main Analysis Report](../../claude.md)** - Comprehensive project analysis
- **[Command Reference](command-reference.md)** - All commands with usage examples
- **[German Article](artikel-de.md)** - Deutsche Analyse (2000 Wörter)

---

## Documentation Structure

### 1. Project Analysis

**Location:** `/claude.md`

**Contents:**
- Executive summary of the Guardian Frontend project
- Technology stack deep-dive
- Architecture and microservices overview
- Build system explanation
- Deployment procedures
- Testing strategies
- Development workflows
- Performance best practices
- External dependencies

**Audience:** Developers, architects, technical leads

**Estimated Reading Time:** 45-60 minutes

---

### 2. Command Reference

**Location:** `/docs/claude/command-reference.md`

**Contents:**
- Complete command reference for all build tools
- Usage examples with output samples
- Common workflows and recipes
- Troubleshooting commands
- Advanced usage patterns

**Organized by Category:**
- Setup & Installation
- Development Commands
- Testing Commands
- Build Commands
- Code Quality Commands
- Git Operations
- Deployment Commands
- Debugging & Troubleshooting

**Audience:** All developers, from beginners to advanced

**Estimated Reading Time:** 20-30 minutes

---

### 3. German Article (Deutsche Analyse)

**Location:** `/docs/claude/artikel-de.md`

**Title:** "Guardian Frontend: Eine umfassende technische Analyse der Architektur und Technologie-Stack"

**Contents (auf Deutsch):**
- Projektübersicht
- Technologie-Stack
- Mikroservices-Architektur
- Build-System und Deployment
- Entwicklungsworkflow
- Performance-Optimierung
- Zusammenfassung und Ausblick

**Zielgruppe:** Deutschsprachige Entwickler und technische Entscheider

**Wortanzahl:** ~2000 Wörter

**Geschätzte Lesezeit:** 12-15 Minuten

---

## Existing Official Documentation

The Guardian Frontend project already has extensive official documentation in the `/docs/` directory:

### Getting Started (01-start-here/)

1. **[Installation Steps](../01-start-here/01-installation-steps.md)**
   - Prerequisites (Node.js, Java, SBT)
   - Setup procedures
   - First-time configuration
   - Troubleshooting common setup issues

2. **[How to Deploy](../01-start-here/03-how-to-deploy.md)**
   - Deployment process overview
   - Riff-Raff usage
   - Stage promotion
   - Rollback procedures

3. **[Troubleshooting](../01-start-here/04-troubleshooting.md)**
   - Common errors and solutions
   - Debugging techniques
   - Performance issues
   - Build failures

4. **[Development Tips](../01-start-here/05-development-tips.md)**
   - IDE setup
   - Code organization
   - Best practices
   - Productivity tips

5. **[Testing Tips](../01-start-here/06-testing-tips.md)**
   - Writing tests
   - Test organization
   - Mocking strategies
   - CI/CD integration

6. **[FAQs](../01-start-here/07-faqs.md)**
   - Frequently asked questions
   - Quick answers to common queries

7. **[Incidents](../01-start-here/08-incidents.md)**
   - Incident response procedures
   - On-call guidelines
   - Escalation paths

### Architecture (02-architecture/)

1. **[Applications Architecture](../02-architecture/01-applications-architecture.md)**
   - Overview of all 12+ microservices
   - Request routing
   - Service responsibilities
   - Inter-service communication

2. **[Fronts Architecture](../02-architecture/02-fronts-architecture.md)**
   - Front page system design
   - Facia and Facia-Press interaction
   - Caching strategy
   - Collection management

3. **[Libraries We Use](../02-architecture/03-libraries-we-use.md)**
   - Dependency overview
   - Version management
   - Update policies

4. **[Archiving](../02-architecture/04-archiving.md)**
   - Legacy content handling
   - Archive system
   - URL mapping

5. **[CSS Architecture Principles](../02-architecture/05-architecture-principles-for-css.md)**
   - CSS organization
   - Naming conventions
   - SASS/SCSS patterns
   - Responsive design

6. **[Client-Side Architecture](../02-architecture/06-client-side-architecture.md)**
   - JavaScript module system
   - Progressive enhancement
   - Asset loading strategy
   - Performance optimization

### Development How-Tos (03-dev-howtos/)

Practical guides for specific tasks:

- **A/B Testing:** Setting up experiments
- **Deployment:** Step-by-step deployment guide
- **Guardian Embeds:** Embedding Guardian content
- **Inline SVGs:** SVG handling and optimization
- **Interactives:** Developing interactive content
- **Pressing Fronts:** Front page compilation
- **Testing Locally:** Local development setup
- **Testing on AWS:** AMI and CloudFormation testing
- **AMP:** Google AMP implementation
- **Email Workflows:** Email rendering and sending
- **Special Report Tones:** Custom content styling
- **Analytics:** Tracking implementation
- **Reader Revenue:** Testing revenue features
- **Sport Tournaments:** Sports event configuration

### Quality Standards (04-quality/)

- **[Browser Support](../04-quality/01-browser-support.md)**
  - Supported browsers
  - Testing matrix
  - Progressive enhancement strategy

- **Accessibility**
  - WCAG 2.1 AA compliance
  - Testing procedures
  - Common issues

- **Security**
  - Security best practices
  - Authentication
  - Data protection

- **Performance**
  - Performance budgets
  - Optimization techniques
  - Monitoring

---

## Documentation Comparison

### Claude Documentation vs. Official Documentation

| Aspect | Official Docs | Claude Docs |
|--------|--------------|-------------|
| **Scope** | Detailed, task-specific | High-level overview |
| **Depth** | Deep, practical | Comprehensive analysis |
| **Format** | Step-by-step guides | Narrative analysis |
| **Target** | Daily development tasks | Understanding architecture |
| **Maintenance** | Regularly updated | Snapshot in time |
| **Best For** | How to do X | Why and what is X |

### When to Use Each

**Use Official Documentation When:**
- Setting up development environment
- Deploying to production
- Implementing specific features
- Following Guardian-specific processes
- Troubleshooting known issues
- Learning Guardian conventions

**Use Claude Documentation When:**
- Onboarding new team members
- Understanding overall architecture
- Evaluating technology choices
- Planning major refactors
- Creating technical presentations
- Explaining the system to stakeholders

---

## Key Insights from Analysis

### 1. Architectural Insights

**Microservices Pattern:**
- 12+ specialized Play applications
- Nginx-based routing
- Independent deployment capability
- Service-specific scaling

**Performance Strategy:**
- Sub-500ms response target
- Single I/O per request rule
- Aggressive caching (Facia-Press)
- S3-backed static assets

**Frontend Strategy:**
- Progressive enhancement
- Multiple JavaScript bundles
- AMD module loading
- Feature detection

### 2. Technology Insights

**Backend:**
- Scala 2.13 with Play Framework
- Apache Pekko for concurrency
- AWS SDK v2 (v1 removed)
- Comprehensive testing with ScalaTest

**Frontend:**
- TypeScript for type safety
- Webpack for bundling
- Jest for testing
- React/Preact for components

**Build:**
- Two-stage build (client then server)
- SBT for Scala compilation
- Yarn + Webpack for assets
- Make for orchestration

### 3. Development Insights

**Development Workflow:**
- Watch mode for rapid iteration
- Comprehensive linting
- Automated testing
- GitHub Actions CI/CD

**Code Quality:**
- Strict compiler warnings
- Scalafmt for Scala
- ESLint + Prettier for JS
- Stylelint for CSS

**Deployment:**
- Riff-Raff deployment tool
- AMI-based deployments
- Blue-green deployments
- Health check validation

---

## Getting Started Recommendations

### For New Developers

1. **Read in This Order:**
   1. `claude.md` - Get the big picture
   2. `docs/01-start-here/01-installation-steps.md` - Set up your environment
   3. `docs/02-architecture/01-applications-architecture.md` - Understand the architecture
   4. `docs/claude/command-reference.md` - Learn the commands
   5. `docs/01-start-here/05-development-tips.md` - Best practices

2. **Then Explore:**
   - Specific how-to guides as needed
   - Quality standards documentation
   - Architecture deep-dives

### For Experienced Developers

1. **Quick Scan:**
   - `claude.md` Executive Summary
   - `docs/claude/command-reference.md` for quick command lookup
   - Architecture docs for deep dives

2. **Focus On:**
   - How-to guides for Guardian-specific processes
   - Quality standards
   - Deployment procedures

### For Architects/Technical Leads

1. **Strategic Reading:**
   - `claude.md` Architecture section
   - `docs/02-architecture/` entire directory
   - Performance and quality standards

2. **Decision Support:**
   - Technology stack analysis
   - Dependency overview
   - Deployment architecture

---

## Documentation Maintenance

### Claude Documentation

**Status:** Static snapshot from November 16, 2025

**Update Strategy:**
- Re-run analysis periodically
- Document major architectural changes
- Keep as historical reference

**Not Maintained For:**
- Daily code changes
- Dependency updates
- Minor feature additions

### Official Documentation

**Status:** Actively maintained by Guardian Frontend team

**Update Frequency:** As needed with code changes

**Contribution:**
- Follow Guardian contribution guidelines
- Update docs with code changes
- Submit PRs to `docs/` directory

---

## Additional Resources

### External Resources

- **The Guardian Website:** https://www.theguardian.com
- **Guardian GitHub:** https://github.com/guardian
- **Play Framework Docs:** https://www.playframework.com/documentation
- **Scala Docs:** https://docs.scala-lang.org
- **TypeScript Docs:** https://www.typescriptlang.org/docs

### Internal Guardian Resources

- **Guardian Content API:** Internal CAPI documentation
- **Facia Tool:** Front page curation tool
- **Guardian Identity:** Authentication system docs
- **Riff-Raff:** Deployment system documentation
- **Pan-Domain Auth:** Internal authentication

### Related Projects

- **Dotcom Rendering:** Modern rendering service
- **Facia Tool:** Front page curation
- **Content API:** Content distribution
- **Guardian Identity:** User authentication
- **Commercial Tools:** Advertising platform

---

## Contributing to Documentation

### Adding to Claude Documentation

If you'd like to expand Claude-generated documentation:

1. Create new files in `docs/claude/`
2. Link from this index
3. Follow markdown conventions
4. Include creation date and version

### Updating Official Documentation

Follow Guardian's contribution process:

1. Create feature branch
2. Update relevant docs in `docs/`
3. Test documentation accuracy
4. Submit pull request
5. Request review from team

---

## Documentation Statistics

### File Counts

- **Official Documentation:** 30+ files
- **Claude Documentation:** 3 files
- **Total Lines (Claude):** ~3,500 lines
- **Total Words (Claude):** ~15,000 words

### Coverage

- **Architecture:** Comprehensive
- **Commands:** Complete
- **Workflows:** Detailed
- **Examples:** Extensive
- **Languages:** English, German

---

## Feedback and Questions

### For Claude Documentation

This is static analysis documentation. For updates or corrections:
- Re-run Claude analysis
- Cross-reference with official docs
- Validate against current codebase

### For Official Documentation

- Check Guardian's internal channels
- Consult team members
- Review GitHub issues
- Submit documentation PRs

---

## Version History

### Version 1.0 (November 16, 2025)

- Initial comprehensive analysis
- Created main analysis report (`claude.md`)
- Created command reference
- Created German article
- Created this index

**Analysis Scope:**
- 12+ microservices
- 516 common Scala files
- Full technology stack
- Complete build system
- Deployment architecture

**Word Count:** ~15,000 words total

**Languages:** English, German (Deutsch)

---

**Last Updated:** November 16, 2025
**Next Review:** As needed for major architectural changes
