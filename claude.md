# Guardian Frontend - Claude AI Assistant Context

## Project Identity

**Name:** Guardian Frontend
**Type:** Production News Platform
**Organization:** The Guardian
**Repository:** https://github.com/guardian/frontend
**Primary URL:** https://www.theguardian.com

## Quick Reference

### What is this project?

The Guardian Frontend is the codebase powering theguardian.com, one of the world's leading news websites. It serves millions of users daily with news, sports, culture, and opinion content.

### Architecture at a Glance

- **Pattern:** Monorepo with 13+ separate Play Framework applications
- **Backend:** Scala 2.13.16 + Play Framework 3.0
- **Frontend:** TypeScript 5.3.3 + JavaScript ES6+
- **Build:** SBT (Scala), Webpack 5 + Make (Frontend)
- **Deployment:** AWS + Riff-Raff
- **Performance Target:** <500ms average response time

## For AI Assistants: How to Help

### Common Tasks

**1. Code Navigation**
- Main backend code: `<app>/app/` (controllers, models, services, views)
- Frontend code: `static/src/javascripts/`
- Shared code: `common/app/`
- Tests: `<app>/test/` (Scala), `*.spec.ts` or `*.test.ts` (JS/TS)
- Configuration: `<app>/conf/`, `common/app/conf/switches/`

**2. Understanding Features**
- A/B tests: `common/app/experiments/` (Scala), `static/src/javascripts/projects/common/modules/experiments/` (JS)
- Fronts: `facia/` and `facia-press/`
- Commercial: `commercial/` and `static/src/javascripts/projects/commercial/`
- Identity: `identity/`
- Content rendering: `article/`, `applications/`

**3. Making Changes**
- Backend: Edit Scala files in `<app>/app/`
- Frontend: Edit TypeScript/JavaScript in `static/src/javascripts/`
- Styles: Edit SCSS in `static/src/stylesheets/`
- Configuration: Modify switches in `common/app/conf/switches/`
- Tests: Add/modify tests in `<app>/test/` or `*.spec.ts`

**4. Running Tasks**
```bash
# Frontend
make install      # Install dependencies
make compile      # Production build
make watch        # Dev server with hot reload
make test         # Run Jest tests
make validate     # Lint and format check

# Backend
./sbt compile     # Compile Scala
./sbt test        # Run tests
./sbt "project dev-build" run  # Start dev server
```

### Key Architectural Concepts

**1. Application Separation**
The project is divided into separate Play applications. Each handles a specific domain:
- `article/` - Article pages
- `facia/` - Front pages (homepage, sections)
- `commercial/` - Ads and commercial features
- `identity/` - User authentication
- `discussion/` - Comments
- `sport/` - Sports features
- etc.

**2. Dotcom Rendering (DCR)**
For articles, this codebase generates JSON and passes it to Dotcom Rendering (separate Node.js service) which renders HTML. Look in `common/app/services/dotcomrendering/` for DCR integration.

**3. Progressive Enhancement**
Frontend uses a three-tier loading strategy:
- Inline blocking JS (critical path)
- Standard bundle (core features)
- Enhanced bundles (progressive features)
- Commercial bundle (separate for ads)

**4. Feature Switches**
Runtime feature toggles in `common/app/conf/switches/`. Features can be enabled/disabled without deployment.

**5. Facia Press**
Front pages are "pressed" (pre-rendered and cached to S3) for performance. The `facia-press/` application handles this.

### Code Style and Conventions

**Scala:**
- 2-space indentation
- MacWire for dependency injection
- Immutable data structures preferred
- Pattern matching for control flow
- Comprehensive error handling

**TypeScript/JavaScript:**
- Tab indentation for TypeScript
- Space indentation for JavaScript (check `.editorconfig`)
- Functional programming patterns
- Prefer `const` over `let`
- Modern ES6+ features
- Type safety where possible

**CSS/SCSS:**
- BEM-like naming conventions
- Mobile-first responsive design
- sass-mq for media queries
- Modular structure

### Important Files

**Build Configuration:**
- `build.sbt` - SBT build definition
- `package.json` - Node dependencies and scripts
- `webpack.config.js` - Webpack configuration
- `tsconfig.json` - TypeScript configuration
- `makefile` - Frontend build orchestration

**Application Configuration:**
- `common/conf/application.conf` - Base config
- `<app>/conf/routes` - URL routing
- `<app>/conf/application.conf` - App-specific config
- `riff-raff.yaml` - Deployment config

**Dependencies:**
- `project/Dependencies.scala` - Scala dependencies
- `package.json` - JavaScript dependencies

### Performance Requirements

**Critical Constraints:**
1. Every request must be cacheable
2. Maximum ONE I/O operation per request (no multiple Content API calls)
3. Average response time <500ms
4. Request timeout at 2 seconds

When suggesting changes, ensure they don't violate these principles.

### Testing Requirements

**Always write tests for:**
- New features
- Bug fixes
- Refactorings that change behavior

**Test Locations:**
- Scala: `<app>/test/`
- JavaScript/TypeScript: `*.spec.ts`, `*.test.ts` files adjacent to code

**Run Tests:**
```bash
make test         # Frontend tests
./sbt test        # Backend tests
```

### Common Gotchas

**1. Asset Hashing**
Compiled assets are hashed. Reference them via the asset manifest, not direct paths.

**2. Content API Rate Limiting**
Maximum one Content API call per request. Use caching and batching.

**3. Switch Configuration**
Features controlled by switches need switch definitions in `common/app/conf/switches/`.

**4. Preact vs React**
The codebase uses Preact but imports it as React via webpack aliases. Keep this in mind.

**5. Module Structure**
The `common/` module is shared by all applications. Changes here affect everything.

### Documentation

**Primary Docs:** `/home/user/guardian_frontend/docs/`

Key sections:
- `01-start-here/` - Setup and onboarding
- `02-architecture/` - System design
- `03-dev-howtos/` - How-to guides
- `04-quality/` - Browser support, accessibility, security
- `05-commercial/` - Commercial features
- `06-features-and-components/` - Feature docs
- `07-performance/` - Performance optimization

### Dependencies and Services

**Guardian Services:**
- Content API - Content retrieval
- Facia API - Fronts data
- Ophan - Analytics
- Discussion API - Comments
- Identity API - User management

**AWS Services:**
- S3 - Static assets, pressed fronts
- CloudFront - CDN
- DynamoDB - NoSQL storage
- CloudWatch - Monitoring
- Systems Manager - Configuration

### Deployment

**Branch:** Main branch deploys to CODE and PROD via Riff-Raff

**Process:**
1. PR merged to main
2. GitHub Actions builds artifacts
3. Uploads to Riff-Raff
4. Manual deployment via Riff-Raff UI
5. Rolling deployment to AWS

**Never directly push to production.** Always use the deployment pipeline.

### Security Considerations

**Be careful with:**
- XSS vulnerabilities (especially with `innerHTML`)
- SQL/NoSQL injection
- CSRF attacks
- Credential exposure
- Dependency vulnerabilities

**Security tools:**
- Dependabot for dependency updates
- ESLint security rules
- Manual security reviews

### When Helping with Bugs

**1. Understand the Context**
- Which application is affected?
- Is it frontend or backend?
- What's the expected vs actual behavior?

**2. Check Common Issues**
- TODOs and FIXMEs in the code (there are many)
- Console logs left in production code
- Unused variables or imports
- Missing error handling

**3. Verify the Fix**
- Does it maintain performance requirements?
- Are there tests?
- Does it follow coding conventions?
- Is it well-documented?

### When Adding Features

**1. Determine the Right Location**
- Which application(s) are affected?
- Is this shared functionality (goes in `common/`)?
- Frontend, backend, or both?

**2. Consider Impact**
- Performance implications?
- Caching implications?
- A/B testing needed?
- Switch control desired?

**3. Follow Patterns**
- Look for similar existing features
- Follow established conventions
- Use dependency injection
- Write tests

### Code Review Checklist

When reviewing or generating code:
- [ ] Follows project conventions
- [ ] Has appropriate tests
- [ ] Maintains performance requirements
- [ ] Handles errors gracefully
- [ ] Is well-documented
- [ ] No security vulnerabilities
- [ ] No console.logs in production code
- [ ] Uses feature switches if appropriate
- [ ] Compatible with target browsers
- [ ] Accessible (WCAG 2.1 AA)

### Quick Command Reference

```bash
# Setup
./setup.sh

# Frontend Development
make install              # Install dependencies
make watch                # Start dev server
make compile              # Production build
make compile-dev          # Development build
make test                 # Run tests
make test-watch           # Run tests in watch mode
make validate             # Lint and format check
make fix                  # Auto-fix linting issues

# Backend Development
./sbt compile             # Compile Scala
./sbt test                # Run tests
./sbt "project dev-build" run  # Start dev server
./sbt clean               # Clean build artifacts

# Linting
yarn eslint-fix <file>    # Fix ESLint errors
./sbt scalafmt            # Format Scala code
```

### Working with Git

**Branch Naming:**
- Feature: `feature/description`
- Bug fix: `fix/description`
- Refactor: `refactor/description`

**Commit Messages:**
- Clear, descriptive messages
- Present tense ("Add feature" not "Added feature")
- Reference issue numbers if applicable

**PR Process:**
1. Create feature branch
2. Make changes with tests
3. Ensure CI passes
4. Request review
5. Address feedback
6. Merge when approved

### Useful Patterns to Know

**1. Scala HTML Templates**
Location: `<app>/app/views/*.scala.html`
These are type-safe templates that compile to Scala.

**2. Play Controllers**
```scala
def action = Action { implicit request =>
  Ok(views.html.myView())
}
```

**3. Frontend Modules**
```javascript
// AMD module pattern
define(['module1', 'module2'], function(module1, module2) {
    // Module code
});
```

**4. Switch Checks**
```scala
if (switches.MySwitch.isSwitchedOn) {
    // Feature enabled
}
```

**5. A/B Tests**
```scala
if (MVTCookie.isParticipating(MyTest)) {
    // User is in test
}
```

### Environment Variables

**Local Development:**
- AWS credentials via Janus
- Configuration in `~/.aws/credentials`
- Environment-specific overrides

**Production:**
- AWS Systems Manager Parameter Store
- Environment variables in deployment config

### Monitoring and Debugging

**Tools:**
- CloudWatch - Logs and metrics
- Sentry - Error tracking
- Ophan - Analytics
- Browser DevTools - Client-side debugging

**Debug Scala:**
```scala
logger.debug("Debug message")
logger.info("Info message")
logger.warn("Warning message")
logger.error("Error message", exception)
```

**Debug JavaScript:**
```javascript
// Use console in development only
if (window.guardian.config.switches.debugMode) {
    console.log('Debug info');
}
```

### What Makes This Codebase Special

**1. Scale**
Millions of users daily, high traffic spikes during major news events.

**2. Performance**
Aggressive caching, sub-500ms response times, progressive enhancement.

**3. Progressive Enhancement**
Works on all browsers, enhanced features for modern browsers.

**4. Editorial Workflow**
Tight integration with Guardian's CMS and editorial tools.

**5. Commercial Balance**
Ad-supported but reader-focused, with careful UX consideration.

### When You're Stuck

**1. Check Documentation**
Extensive docs in `/docs/` folder.

**2. Search for Patterns**
Grep for similar features or implementations.

**3. Look at Tests**
Tests often show how features are meant to be used.

**4. Check Git History**
`git log` and `git blame` can provide context.

**5. Ask for Clarification**
It's a large codebase—asking questions is expected.

### Final Tips

- **Performance first** - Always consider the impact on load time
- **Progressive enhancement** - Core features should work everywhere
- **Test everything** - Comprehensive testing is crucial
- **Document decisions** - Leave comments explaining why, not just what
- **Security matters** - This is a public-facing platform with millions of users

---

This context document should help you understand and work with the Guardian Frontend codebase effectively. For detailed information, refer to the comprehensive documentation in the `/docs/` folder and the `TECHNICAL_OVERVIEW.md` file.

**Last Updated:** 2025-11-17
