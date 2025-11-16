# Guardian Frontend - Command Reference Guide

**Version:** 1.0
**Last Updated:** November 16, 2025
**Audience:** All developers working on Guardian Frontend

---

## Table of Contents

1. [Setup & Installation](#setup--installation)
2. [Development Commands](#development-commands)
3. [Testing Commands](#testing-commands)
4. [Build Commands](#build-commands)
5. [Code Quality Commands](#code-quality-commands)
6. [Git Operations](#git-operations)
7. [Deployment Commands](#deployment-commands)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Common Workflows](#common-workflows)
10. [Advanced Usage](#advanced-usage)

---

## Setup & Installation

### Automated Setup (Recommended)

#### Full Setup Script

```bash
./setup.sh
```

**What it does:**
- Checks for required tools (Node.js, Java, SBT)
- Installs Node dependencies via Yarn
- Downloads Scala dependencies via SBT
- Compiles client assets
- Compiles Scala code
- Runs initial tests

**Expected output:**
```
✓ Checking Node.js version (22.14.0)
✓ Checking Java version (Corretto 11)
✓ Installing Node dependencies...
✓ Downloading Scala dependencies...
✓ Compiling client assets...
✓ Compiling Scala code...
✓ Setup complete!
```

**Time:** 10-15 minutes (first run)

---

### Manual Setup

#### 1. Install Node Dependencies

```bash
make install
```

**Equivalent to:**
```bash
yarn install
```

**What it does:**
- Installs all Node packages from `package.json`
- Uses Yarn 4.1.1
- Creates `node_modules/` directory

**Expected output:**
```
➤ YN0000: ┌ Resolution step
➤ YN0000: └ Completed in 2s 345ms
➤ YN0000: ┌ Fetch step
➤ YN0000: └ Completed in 5s 123ms
➤ YN0000: ┌ Link step
➤ YN0000: └ Completed in 1s 789ms
➤ YN0000: Done with warnings in 9s 257ms
```

**When to use:**
- First-time setup
- After pulling latest changes with package.json updates
- When `node_modules/` is deleted
- After changing Node.js version

---

#### 2. Download Scala Dependencies

```bash
sbt update
```

**What it does:**
- Downloads all Scala/Java dependencies
- Resolves transitive dependencies
- Populates local Ivy cache (`~/.ivy2/cache/`)

**Expected output:**
```
[info] Updating root...
[info] Resolved root dependencies
[info] Fetching artifacts of root
[info] Fetched artifacts of root
[success] Total time: 45 s
```

**When to use:**
- First-time setup
- After changing dependencies in `project/Dependencies.scala`
- After clearing Ivy cache

---

#### 3. Compile Client Assets

```bash
make compile
```

**What it does:**
- Compiles TypeScript → JavaScript
- Compiles SCSS → CSS
- Bundles with Webpack
- Optimizes and minifies
- Generates hash-based filenames
- Outputs to `static/target/`, `static/hash/`

**Expected output:**
```
✓ Building client assets
  ✓ Compiling TypeScript
  ✓ Compiling SCSS
  ✓ Bundling with Webpack
  ✓ Optimizing assets
✓ Client build complete (45.2s)
```

**Build artifacts:**
```
static/target/javascripts/
static/target/stylesheets/
static/hash/
common/conf/assets/assets.map
```

---

#### 4. Compile Scala Code

```bash
sbt compile
```

**What it does:**
- Compiles all Scala source files
- Type checks
- Generates `.class` files
- Outputs to `target/scala-2.13/classes/`

**Expected output:**
```
[info] Compiling 2456 Scala sources to target/scala-2.13/classes ...
[success] Total time: 62 s, completed Nov 16, 2025, 10:45:23 AM
```

**When to use:**
- First-time setup
- After modifying Scala code
- Before running applications

---

## Development Commands

### Watch Mode (Hot Reload)

#### Frontend Watch Mode

```bash
make compile-watch
```

**What it does:**
- Watches for file changes
- Auto-recompiles TypeScript, JavaScript, SCSS
- Fast incremental builds
- Shows compilation errors in terminal

**Expected output:**
```
✓ Watching for changes...
  [10:45:23] Change detected: static/src/javascripts/Article.ts
  [10:45:24] ✓ Recompiled in 1.2s
  [10:45:30] Change detected: static/src/stylesheets/main.scss
  [10:45:31] ✓ Recompiled in 0.8s
```

**When to use:**
- Active frontend development
- Working on JavaScript/TypeScript
- Styling with SCSS/CSS
- Keep running in dedicated terminal

**Pro tip:** Run in split terminal alongside application server

---

#### Development Build (One-Time)

```bash
make compile-dev
```

**Difference from `make compile`:**
- Faster build (no minification)
- Source maps enabled
- No optimization
- Larger file sizes
- Better debugging experience

**When to use:**
- Quick local builds
- Debugging frontend issues
- Testing without full optimization

---

### Running Applications

#### Run Specific Application

```bash
sbt "project article" run
```

**Applications available:**
- `article` - Article and live blog rendering
- `facia` - Front page rendering
- `applications` - Galleries, videos, interactives
- `sport` - Sports content
- `discussion` - Comments system
- `commercial` - Advertising content
- `onward` - Content recommendations
- `identity` - User authentication
- `admin` - Developer dashboards
- `faciaPress` - Front page compilation
- `archive` - Legacy content
- `rss` - RSS feed generation
- `preview` - Editorial preview

**Expected output:**
```
[info] Set current project to article
[info] Running play.core.server.ProdServerStart

--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.AkkaHttpServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9000

(Server started, use Enter to stop and go back to the console...)
```

**Access:** http://localhost:9000

**When to use:**
- Testing specific application locally
- Debugging backend logic
- Developing new features

---

#### Run Multiple Applications

```bash
# Terminal 1
sbt "project article" run

# Terminal 2
sbt "project facia" run -Dhttp.port=9001

# Terminal 3
sbt "project onward" run -Dhttp.port=9002
```

**Port assignment:**
- Default: 9000
- Override: `-Dhttp.port=PORT`

---

### SBT Interactive Mode

```bash
sbt
```

**Inside SBT shell:**
```scala
// Switch projects
project article
project facia
project common

// Compile
compile

// Run
run

// Test
test

// Continuous compilation
~compile

// Continuous testing
~test

// Exit
exit
```

**Advantages:**
- Faster subsequent commands (JVM stays warm)
- Tab completion
- Command history
- No JVM startup overhead

**When to use:**
- Frequent SBT commands
- Backend development sessions
- Testing multiple projects

---

## Testing Commands

### Frontend Testing (Jest)

#### Run All Jest Tests

```bash
make test
```

**Equivalent to:**
```bash
yarn test
```

**What it does:**
- Runs all Jest test suites
- Uses ts-jest for TypeScript
- jsdom for DOM testing
- Shows coverage report

**Expected output:**
```
PASS  static/src/javascripts/Article.test.ts
PASS  static/src/javascripts/Gallery.test.ts
PASS  static/src/javascripts/utils/fetch.test.ts

Test Suites: 48 passed, 48 total
Tests:       342 passed, 342 total
Snapshots:   12 passed, 12 total
Time:        12.456 s
```

**When to use:**
- Before committing code
- After changing JavaScript/TypeScript
- Verifying tests pass

---

#### Watch Mode for Tests

```bash
make test-watch
```

**Equivalent to:**
```bash
yarn test --watch
```

**What it does:**
- Watches for file changes
- Auto-runs related tests
- Interactive test runner
- Fast feedback loop

**Interactive commands:**
```
› Press a to run all tests.
› Press f to run only failed tests.
› Press p to filter by a filename regex pattern.
› Press t to filter by a test name regex pattern.
› Press q to quit watch mode.
› Press Enter to trigger a test run.
```

**When to use:**
- Active frontend development
- TDD workflow
- Debugging failing tests

---

#### Run Specific Test File

```bash
yarn test Article.test.ts
```

**Or with pattern:**
```bash
yarn test --testPathPattern=Article
```

**When to use:**
- Focusing on specific feature
- Debugging single test
- Faster iteration

---

#### Generate Coverage Report

```bash
yarn test --coverage
```

**Expected output:**
```
---------------------|---------|----------|---------|---------|
File                 | % Stmts | % Branch | % Funcs | % Lines |
---------------------|---------|----------|---------|---------|
All files            |   78.42 |    72.15 |   81.23 |   79.12 |
 Article.ts          |   92.31 |    85.71 |   88.89 |   93.75 |
 Gallery.ts          |   84.62 |    76.92 |   83.33 |   85.71 |
 utils/fetch.ts      |   95.45 |    90.91 |   100   |   95.45 |
---------------------|---------|----------|---------|---------|
```

**HTML report:** `coverage/lcov-report/index.html`

---

### Backend Testing (ScalaTest)

#### Run All Scala Tests

```bash
sbt test
```

**What it does:**
- Runs all ScalaTest suites across all projects
- Includes unit and integration tests
- Parallel execution
- JUnit XML output to `test-results/`

**Expected output:**
```
[info] ArticleTest:
[info] - should render article page correctly
[info] - should return 404 for non-existent articles
[info] - should redirect old URLs
[info] FaciaTest:
[info] - should render front page
[info] - should return pressed JSON
[info] Run completed in 23 seconds.
[info] Total number of tests run: 1,234
[info] Suites: completed 156, aborted 0
[info] Tests: succeeded 1,234, failed 0, canceled 0, ignored 0, pending 0
[info] All tests passed.
[success] Total time: 45 s
```

**When to use:**
- Before committing Scala code
- After changing backend logic
- Verifying tests pass

---

#### Run Tests for Specific Project

```bash
sbt "project article" test
```

**Projects:**
- `common` - Shared library tests
- `article` - Article application tests
- `facia` - Front page tests
- `applications` - Multi-content tests
- etc.

**When to use:**
- Working on specific application
- Faster feedback (fewer tests)
- Debugging application-specific issues

---

#### Run Specific Test Class

```bash
sbt "testOnly *ArticleControllerTest"
```

**With wildcard patterns:**
```bash
sbt "testOnly *Controller*"  # All controller tests
sbt "testOnly *Model*"        # All model tests
```

**When to use:**
- Debugging specific test
- Faster iteration
- Focusing on feature area

---

#### Continuous Testing

```bash
sbt ~test
```

**What it does:**
- Watches for Scala file changes
- Auto-runs affected tests
- Fast feedback loop

**When to use:**
- Active backend development
- TDD workflow
- Refactoring

---

## Build Commands

### Frontend Build

#### Production Build

```bash
make compile
```

**Optimizations:**
- Minification (Terser for JS)
- Tree shaking (dead code elimination)
- Code splitting
- CSS optimization
- Asset hashing for cache busting
- Source map generation (external)

**Output:**
```
static/target/javascripts/boot.js           (45 KB)
static/target/javascripts/enhanced.js       (234 KB)
static/target/stylesheets/main.css          (156 KB)
static/hash/javascripts/boot.abc123.js
static/hash/javascripts/enhanced.def456.js
static/hash/stylesheets/main.ghi789.css
```

**When to use:**
- Before deployment
- Testing production builds locally
- Performance testing

---

#### Development Build

```bash
make compile-dev
```

**Differences:**
- No minification (readable code)
- Inline source maps
- Faster compilation
- Easier debugging
- Larger file sizes

**When to use:**
- Local development
- Debugging frontend issues
- Faster build times

---

### Backend Build

#### Compile Scala Code

```bash
sbt compile
```

**Compiler options:**
- `-Xfatal-warnings` - Warnings as errors
- `-deprecation` - Show deprecation warnings
- `-feature` - Show feature warnings
- `-Xlint` - Enable all linting

**Expected output:**
```
[info] Compiling 2456 Scala sources
[warn] /path/to/File.scala:42: deprecated method
[success] Total time: 62 s
```

---

#### Package Applications

```bash
sbt Universal/packageBin
```

**What it does:**
- Compiles Scala code
- Includes compiled assets
- Creates distributable ZIP files
- Includes start scripts
- Outputs to `target/universal/*.zip`

**Output:**
```
article/target/universal/article-1.0-SNAPSHOT.zip
facia/target/universal/facia-1.0-SNAPSHOT.zip
applications/target/universal/applications-1.0-SNAPSHOT.zip
...
```

**When to use:**
- Preparing for deployment
- Testing packaged applications
- Creating release artifacts

---

#### Package Specific Application

```bash
sbt "project article" Universal/packageBin
```

**When to use:**
- Faster builds (single app)
- Testing specific application

---

### Clean Builds

#### Clean Frontend Build

```bash
make clean
```

**What it does:**
- Removes `static/target/`
- Removes `static/hash/`
- Cleans Webpack cache

---

#### Clean Scala Build

```bash
sbt clean
```

**What it does:**
- Removes all `target/` directories
- Deletes compiled `.class` files
- Clears incremental compilation cache

**When to use:**
- Build issues
- Weird compilation errors
- After major dependency changes

---

#### Full Clean

```bash
make clean
sbt clean
```

**Nuclear option:** Also remove dependencies
```bash
rm -rf node_modules/
rm -rf ~/.ivy2/cache/
make install
sbt update
```

---

## Code Quality Commands

### Linting

#### Validate All Code

```bash
make validate
```

**What it does:**
- Runs ESLint on JavaScript/TypeScript
- Runs Stylelint on CSS/SCSS
- Checks TypeScript types
- Validates formatting

**Expected output:**
```
✓ ESLint: No errors found
✓ Stylelint: No errors found
✓ TypeScript: No type errors
✓ All validation passed
```

**Exit codes:**
- `0` - All checks passed
- `1` - Errors found

**When to use:**
- Before committing code
- In pre-commit hooks
- In CI/CD pipeline

---

#### Auto-Fix Linting Issues

```bash
make fix
```

**What it does:**
- Runs ESLint with `--fix`
- Runs Stylelint with `--fix`
- Applies Prettier formatting
- Fixes auto-fixable issues only

**Expected output:**
```
✓ ESLint: Fixed 15 issues
✓ Stylelint: Fixed 8 issues
✓ Prettier: Formatted 23 files
✓ Auto-fix complete
```

**When to use:**
- Before committing
- After large refactors
- Cleaning up code

---

#### Lint JavaScript Only

```bash
yarn lint
```

**Or:**
```bash
npx eslint static/src/javascripts/
```

**With auto-fix:**
```bash
yarn lint --fix
```

---

#### Lint CSS Only

```bash
yarn lint:css
```

**Or:**
```bash
npx stylelint "static/src/stylesheets/**/*.scss"
```

**With auto-fix:**
```bash
yarn lint:css --fix
```

---

#### TypeScript Type Checking

```bash
yarn tsc --noEmit
```

**What it does:**
- Type checks TypeScript files
- No code generation
- Reports type errors

**Expected output:**
```
✓ No type errors found
```

**Or with errors:**
```
static/src/javascripts/Article.ts:42:15 - error TS2345:
  Argument of type 'string' is not assignable to parameter of type 'number'.

Found 1 error.
```

---

### Scala Formatting

#### Check Formatting

```bash
sbt scalafmtCheckAll
```

**What it does:**
- Checks Scala code formatting
- Uses Scalafmt rules from `.scalafmt.conf`
- Does not modify files

**Expected output:**
```
[info] All Scala sources are formatted with scalafmt
[success] Total time: 3 s
```

**Or with errors:**
```
[error] File not formatted: article/app/controllers/ArticleController.scala
[error] Total time: 3 s
```

---

#### Auto-Format Code

```bash
sbt scalafmtAll
```

**What it does:**
- Formats all Scala source files
- Applies `.scalafmt.conf` rules
- Modifies files in-place

**When to use:**
- Before committing Scala code
- After writing new code
- Cleaning up formatting

---

## Git Operations

### Common Git Workflows

#### Check Status

```bash
git status
```

**Expected output:**
```
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  modified:   article/app/controllers/ArticleController.scala
  modified:   static/src/javascripts/Article.ts
```

---

#### Create Feature Branch

```bash
git checkout -b feature/my-feature
```

**Naming conventions:**
- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Refactoring
- `docs/` - Documentation changes
- `test/` - Test additions/fixes

---

#### Commit Changes

```bash
# Stage files
git add .

# Commit with message
git commit -m "feat: add new article rendering feature"
```

**Commit message format:**
```
<type>: <description>

[optional body]

[optional footer]
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `refactor` - Code refactoring
- `test` - Test changes
- `docs` - Documentation
- `style` - Formatting
- `chore` - Build/tooling

---

#### Push Changes

```bash
git push origin feature/my-feature
```

**Create PR:**
```bash
# Use GitHub web interface
# Or with GitHub CLI:
gh pr create --title "Add new article rendering" --body "Description..."
```

---

#### Pull Latest Changes

```bash
# Update main branch
git checkout main
git pull origin main

# Rebase feature branch
git checkout feature/my-feature
git rebase main
```

---

### Pre-Commit Checks

**Run before committing:**
```bash
make validate        # Lint checks
make test            # Frontend tests
sbt test             # Backend tests
sbt scalafmtCheckAll # Format check
```

**Or all at once:**
```bash
make validate && make test && sbt test && sbt scalafmtCheckAll
```

---

## Deployment Commands

### Riff-Raff Deployment

#### Deploy to CODE (Staging)

**Via Riff-Raff UI:**
1. Go to https://riffraff.gutools.co.uk
2. Select project: `frontend`
3. Select build number
4. Deploy to `CODE` stage
5. Monitor deployment progress

**Configuration:** `riff-raff.yaml`

---

#### Deploy to PROD (Production)

**Prerequisites:**
- Successful CODE deployment
- Testing in CODE environment
- Approval from team

**Process:**
1. Go to Riff-Raff UI
2. Select same build as CODE
3. Deploy to `PROD` stage
4. Monitor deployment
5. Verify health checks

---

#### Health Checks

```bash
# Frontend health check
curl https://www.theguardian.com/uk

# Admin health check
curl https://frontend.gutools.co.uk/_healthcheck
```

**Expected response:**
```json
{
  "status": "ok",
  "version": "1.0-SNAPSHOT",
  "checks": {
    "database": "ok",
    "content-api": "ok"
  }
}
```

---

### Build for Deployment

#### Full Production Build

```bash
# Clean previous builds
make clean
sbt clean

# Install dependencies
make install
sbt update

# Build frontend
make compile

# Build backend
sbt compile

# Package applications
sbt Universal/packageBin
```

**This is typically done by CI/CD (GitHub Actions).**

---

## Debugging & Troubleshooting

### Frontend Debugging

#### Check Webpack Build

```bash
make compile-dev 2>&1 | tee build.log
```

**Look for:**
- Compilation errors
- Module not found errors
- Circular dependencies
- Bundle size warnings

---

#### Debug TypeScript Compilation

```bash
yarn tsc --noEmit --listFiles
```

**Shows:**
- All files being compiled
- Type resolution
- Configuration issues

---

#### Check Asset Hashing

```bash
cat common/conf/assets/assets.map
```

**Expected format:**
```json
{
  "javascripts/boot.js": "javascripts/boot.abc123.js",
  "stylesheets/main.css": "stylesheets/main.def456.css"
}
```

---

### Backend Debugging

#### Verbose SBT Compilation

```bash
sbt -v compile
```

**Shows:**
- Detailed compilation steps
- Dependency resolution
- Classpath information

---

#### Check Classpath

```bash
sbt "show fullClasspath"
```

**When to use:**
- Dependency conflicts
- Missing libraries
- Classpath issues

---

#### Debug Running Application

```bash
sbt -jvm-debug 5005 "project article" run
```

**Then connect debugger to port 5005**

---

### Dependency Debugging

#### Check Dependency Tree (Scala)

```bash
sbt dependencyTree
```

**Shows:**
- All dependencies
- Transitive dependencies
- Version conflicts

---

#### Check Dependency Tree (JavaScript)

```bash
yarn why <package-name>
```

**Example:**
```bash
yarn why react
```

**Output:**
```
├─ @guardian/component@1.0.0
│  └─ react@18.3.1
└─ react@18.3.1
```

---

#### Find Dependency Version

```bash
# Scala
grep -r "libraryDependencies" project/

# JavaScript
cat package.json | grep <package-name>
```

---

### Performance Profiling

#### Webpack Build Performance

```bash
make compile -- --progress --profile
```

**Shows:**
- Compilation time per module
- Bottlenecks
- Optimization opportunities

---

#### SBT Compilation Time

```bash
sbt -Dsbt.task.timings=true compile
```

**Output:**
```
[info] Compiling...
[info]   sources: 2456 files (45.2s)
[info]   scalac: 45.2s
[info]   total: 62.3s
```

---

## Common Workflows

### Daily Development Workflow

```bash
# 1. Pull latest changes
git checkout main
git pull origin main

# 2. Create feature branch
git checkout -b feature/my-feature

# 3. Start watch mode (Terminal 1)
make compile-watch

# 4. Start application (Terminal 2)
sbt "project article" run

# 5. Make changes to code

# 6. Run tests
make test
sbt test

# 7. Check code quality
make validate
sbt scalafmtCheckAll

# 8. Commit changes
git add .
git commit -m "feat: implement feature"

# 9. Push and create PR
git push origin feature/my-feature
```

---

### Bug Fix Workflow

```bash
# 1. Reproduce bug locally
sbt "project article" run

# 2. Write failing test
# Edit test file
sbt "testOnly *ArticleTest"  # Verify it fails

# 3. Fix bug
# Edit source code

# 4. Verify test passes
sbt "testOnly *ArticleTest"

# 5. Run all tests
sbt test
make test

# 6. Commit fix
git add .
git commit -m "fix: resolve article rendering issue"

# 7. Push and create PR
git push origin fix/bug-name
```

---

### Refactoring Workflow

```bash
# 1. Ensure all tests pass
make validate
make test
sbt test

# 2. Make refactoring changes
# Edit source code

# 3. Check types and compilation
sbt compile
yarn tsc --noEmit

# 4. Run tests frequently
sbt ~test        # Continuous testing

# 5. Format code
sbt scalafmtAll
make fix

# 6. Final validation
make validate
sbt test
make test

# 7. Commit refactoring
git commit -m "refactor: improve article controller structure"
```

---

### Dependency Update Workflow

#### Update JavaScript Dependency

```bash
# 1. Check current version
yarn why <package>

# 2. Update package
yarn up <package>

# Or update to specific version
yarn up <package>@<version>

# 3. Test changes
make test

# 4. Rebuild
make compile

# 5. Commit
git commit -m "chore: update <package> to <version>"
```

#### Update Scala Dependency

```bash
# 1. Edit project/Dependencies.scala
# Change version number

# 2. Update dependencies
sbt update

# 3. Test changes
sbt test

# 4. Commit
git commit -m "chore: update <library> to <version>"
```

---

## Advanced Usage

### Parallel Builds

#### Build Multiple Applications

```bash
sbt "project article" Universal/packageBin & \
sbt "project facia" Universal/packageBin & \
sbt "project applications" Universal/packageBin & \
wait
```

**Note:** May increase memory usage

---

### Custom SBT Tasks

#### Show Project Structure

```bash
sbt projects
```

**Output:**
```
[info] In file:/home/user/guardian_frontend/
[info]     admin
[info]     applications
[info]     archive
[info]     article
[info]     commercial
[info]     common
[info]     ...
```

---

#### Show Settings

```bash
sbt "show scalaVersion"
sbt "show version"
sbt "show baseDirectory"
```

---

### Environment Variables

#### Custom Play Configuration

```bash
# Development
sbt -Dconfig.file=conf/application.dev.conf run

# Production-like
sbt -Dconfig.resource=application.prod.conf run
```

---

#### Custom Ports

```bash
sbt "project article" "run 9001"

# Or
sbt -Dhttp.port=9001 "project article" run
```

---

#### JVM Options

```bash
# Increase memory
sbt -J-Xmx4G compile

# Remote debugging
sbt -jvm-debug 5005 run

# Enable JMX monitoring
sbt -Dcom.sun.management.jmxremote run
```

---

### Webpack Customization

#### Analyze Bundle Size

```bash
make compile -- --analyze
```

**Opens browser with bundle analyzer**

---

#### Source Maps

```bash
# Development (inline source maps)
make compile-dev

# Production (external source maps)
make compile
```

---

### Testing Strategies

#### Test Coverage Threshold

```bash
yarn test --coverage --coverageThreshold='{"global":{"statements":80}}'
```

**Fails if coverage < 80%**

---

#### Watch Specific Tests

```bash
yarn test --watch --testPathPattern=Article
```

---

#### Update Snapshots

```bash
yarn test -u
```

**When to use:**
- After intentional UI changes
- Updating component snapshots

---

## Quick Reference Card

### Most Common Commands

```bash
# Setup
./setup.sh                      # Full automated setup
make install                    # Install Node dependencies

# Development
make compile-watch              # Watch mode for assets
sbt "project article" run       # Run article app

# Testing
make test                       # Jest tests
sbt test                        # Scala tests
make validate                   # Lint all code

# Building
make compile                    # Production frontend build
sbt compile                     # Compile Scala
sbt Universal/packageBin        # Package for deployment

# Code Quality
make fix                        # Auto-fix linting
sbt scalafmtAll                 # Format Scala code

# Git
git checkout -b feature/name    # New branch
git add . && git commit         # Stage and commit
git push origin branch-name     # Push changes
```

---

### Keyboard Shortcuts

**SBT Interactive:**
- `Tab` - Auto-complete
- `Ctrl+C` - Cancel task
- `Ctrl+D` - Exit SBT
- `↑/↓` - Command history

**Jest Watch Mode:**
- `a` - Run all tests
- `f` - Run failed tests only
- `p` - Filter by filename
- `t` - Filter by test name
- `q` - Quit watch mode

---

## Troubleshooting Quick Fixes

### Common Issues

#### "Out of Memory" Error

```bash
# Increase SBT memory
export SBT_OPTS="-Xmx4G -XX:+UseG1GC"
sbt compile
```

---

#### "Port 9000 Already in Use"

```bash
# Find process
lsof -i :9000

# Kill process
kill -9 <PID>

# Or use different port
sbt "run 9001"
```

---

#### "Cannot Find Module" (JavaScript)

```bash
# Reinstall dependencies
rm -rf node_modules/
make install
```

---

#### "Compilation Failed" (Scala)

```bash
# Clean and rebuild
sbt clean
sbt compile
```

---

#### "Tests Failing After Merge"

```bash
# Update dependencies
make install
sbt update

# Rebuild everything
make clean && sbt clean
make compile
sbt compile

# Run tests
make test
sbt test
```

---

## Additional Resources

- **Official Docs:** `/docs/01-start-here/`
- **Architecture Docs:** `/docs/02-architecture/`
- **How-To Guides:** `/docs/03-dev-howtos/`
- **Main Analysis:** `/claude.md`
- **Documentation Index:** `/docs/claude/index.md`

---

**Last Updated:** November 16, 2025
**Maintained By:** Claude Analysis (Static Documentation)
