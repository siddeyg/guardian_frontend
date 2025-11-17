# Guardian Frontend - Code Quality Analysis

## Executive Summary

This document provides an analysis of code quality issues, technical debt, and potential improvements identified in the Guardian Frontend codebase.

**Analysis Date:** 2025-11-17
**Methodology:** Automated scanning + manual code review
**Scope:** Full repository scan

## Overview

The Guardian Frontend is a mature, well-maintained codebase with high overall code quality. However, like any large-scale production system, there are areas for improvement and technical debt to address.

**Key Findings:**
- 47+ TODO/FIXME comments indicating known issues or planned improvements
- 24 console.log statements in production code (debugging artifacts)
- 98 uses of `innerHTML` or `dangerouslySetInnerHTML` (potential XSS vectors)
- Several deprecated code patterns
- Some incomplete migrations and feature implementations

## 1. TODOs and FIXMEs

### 1.1 Critical TODOs

**Location:** `identity/app/form/PrivacyMapping.scala:54`
```scala
/** FIXME: Once GDPR goes live, clean Mongo DB of old consents, and remove this method.
```
**Issue:** Post-GDPR cleanup task appears incomplete
**Impact:** Technical debt, potential data compliance issue
**Recommendation:** Verify GDPR requirements and complete cleanup

---

**Location:** `identity/app/idapiclient/IdApiClient.scala:275`
```scala
.withBody(body.getOrElse("")) // FIXME: DELETE should not have a body
```
**Issue:** HTTP DELETE request incorrectly includes body
**Impact:** Non-standard HTTP usage, potential API issues
**Recommendation:** Refactor to remove body from DELETE requests

---

**Location:** `identity/app/idapiclient/responses/Error.scala:5`
```scala
/** FIXME: This seems to be exactly the same as com.gu.identity.model.Error
    from identity-request library. Is this only
```
**Issue:** Code duplication between local and library models
**Impact:** Maintenance overhead, potential inconsistency
**Recommendation:** Consolidate to use library model only

### 1.2 Feature Completeness TODOs

**Location:** `sport/app/rugby/model/paRugby.scala:73`
```scala
Stage.Group // TODO figure out how to get stage from PA data as not obvious
```
**Issue:** Rugby match staging logic incomplete
**Impact:** Potentially incorrect match stage display
**Recommendation:** Work with PA (Press Association) to understand data format

---

**Location:** `sport/app/rugby/model/paRugby.scala:85`
```scala
case "Extra time" => Status.ExtraTimeFirstHalf // TODO not equivalent
```
**Issue:** Rugby extra time status mapping imprecise
**Impact:** Incorrect match status display
**Recommendation:** Define correct mapping for extra time statuses

---

**Location:** `common/app/model/trails.scala:92`
```scala
/** TODO - this should be set in the Facia tool */
```
**Issue:** Data should come from CMS tool, currently hardcoded
**Impact:** Manual content management, potential errors
**Recommendation:** Implement Facia tool integration

---

**Location:** `common/app/model/ShareLinks.scala:122`
```scala
// TODO: Use campaign codes
```
**Issue:** Analytics campaign tracking not implemented
**Impact:** Lost analytics data, incomplete campaign tracking
**Recommendation:** Add UTM campaign parameters to share links

### 1.3 Data Model TODOs

**Location:** `common/app/model/dotcomrendering/DotcomRenderingDataModel.scala:62`
```scala
webPublicationDateDisplay: String, // TODO remove
```
**Issue:** Deprecated field still in data model
**Impact:** Unnecessary data transfer, DCR compatibility concern
**Recommendation:** Coordinate with DCR team to remove deprecated field

---

**Location:** `common/app/model/dotcomrendering/Trail.scala:21-22`
```scala
image: Option[String], // TODO: This can be deprecated after 'masterImage' is supported in DCR
carouselImages: Map[String, Option[String]], // TODO: This can be deprecated after 'masterImage' is supported in DCR
```
**Issue:** Duplicate image fields pending DCR upgrade
**Impact:** Increased payload size, maintenance overhead
**Recommendation:** Complete DCR masterImage migration

---

**Location:** `common/app/model/dotcomrendering/DotcomRenderingSupportTypes.scala:68`
```scala
// TODO simplify date fields when DCR is ready
```
**Issue:** Complex date handling pending DCR improvements
**Impact:** Overly complex serialization logic
**Recommendation:** Simplify after DCR date handling upgrade

### 1.4 Business Logic TODOs

**Location:** `onward/app/controllers/NavigationController.scala:56`
```scala
// TODO:
```
**Issue:** Empty TODO with no description
**Impact:** Unknown - requires investigation
**Recommendation:** Add description or remove if obsolete

---

**Location:** `sport/app/football/implicits/Football.scala:131`
```scala
// round of 16 (TODO)
```
**Issue:** Tournament round logic incomplete
**Impact:** Potential incorrect tournament bracket display
**Recommendation:** Implement round of 16 handling

---

**Location:** `facia/app/agents/MostViewedAgent.scala:16`
```scala
// todo: better typing for country codes
```
**Issue:** Country codes use weak typing (likely strings)
**Impact:** Potential runtime errors, poor type safety
**Recommendation:** Create typed country code enum/ADT

### 1.5 Technical Debt TODOs

**Location:** `admin/app/football/model/PrevResult.scala:21`
```scala
// TODO: check if this class is used anywhere
```
**Issue:** Potentially unused code
**Impact:** Code bloat, maintenance overhead
**Recommendation:** Search for usage, remove if unused

---

**Location:** `identity/test/controllers/EditProfileControllerTest.scala:25`
```scala
//TODO test form validation and population of form fields.
```
**Issue:** Missing test coverage
**Impact:** Reduced confidence in form validation
**Recommendation:** Add comprehensive form validation tests

---

**Location:** `common/app/model/Tag.scala:116`
```scala
/** TODO: figure out if this is actually being used. If so, refactor it.
```
**Issue:** Uncertain code usage, needs refactoring
**Impact:** Potential dead code or complex logic
**Recommendation:** Determine usage and refactor or remove

## 2. Console Logging Issues

### 2.1 Production Console Logs

**Finding:** 24 occurrences of `console.log`, `console.error`, or `console.warn` in production code

**Problematic Locations:**
- `static/src/javascripts/boot.js:2`
- `static/src/javascripts/bootstraps/standard/atoms.js:1`
- `static/src/javascripts/bootstraps/standard/main.js:1`
- `static/src/javascripts/lib/robust.ts:1`
- `static/src/javascripts/lib/raven.ts:1`
- `static/src/javascripts/projects/commercial/detect-adblock.ts:2`

**Issues:**
1. **Performance:** Console operations can be slow in production
2. **Information Disclosure:** May leak sensitive information
3. **Noise:** Clutters browser console for users
4. **Professionalism:** Appears unpolished

**Recommendation:**
```typescript
// Bad
console.log('Debug info');

// Good - conditional logging
if (window.guardian.config.switches.debugMode) {
    console.log('Debug info');
}

// Better - use proper error reporting
import { reportError } from 'lib/report-error';
reportError(new Error('Something went wrong'), { feature: 'myFeature' });
```

### 2.2 Debug Logging in Scala

**Finding:** Several debug log statements that may be too verbose

**Locations:**
- `project/VersionInfo.scala:72` - Build-time logging (acceptable)
- `identity/app/http/HeaderLoggingFilter.scala:22,26,31` - Request header logging
- `identity/app/idapiclient/IdApiClient.scala:107,122` - ExactTarget API logging

**Issues:**
1. **Performance:** Debug logging in hot paths
2. **Log Volume:** Excessive logging in production
3. **Sensitive Data:** Headers may contain sensitive information

**Recommendation:**
- Use appropriate log levels (debug for development, info/warn/error for production)
- Ensure sensitive data is redacted
- Use structured logging for better searchability

## 3. Security Concerns

### 3.1 innerHTML Usage

**Finding:** 98 uses of `innerHTML` or `dangerouslySetInnerHTML`

**Risk:** Cross-Site Scripting (XSS) vulnerabilities if user input is inserted

**High-Risk Locations:**
```
static/src/javascripts/projects/common/modules/discussion/comment-box.js:12
static/src/javascripts/projects/common/modules/discussion/comments.js:2
static/src/javascripts/projects/journalism/modules/render-campaign.js:2
static/src/javascripts/projects/common/modules/identity/modules/show-errors.js:2
```

**Analysis:**
- Many uses are in test files (acceptable)
- Some are in discussion/comments (high risk - user-generated content)
- Some are in campaign rendering (medium risk - CMS content)

**Recommendation:**
1. **Audit all innerHTML usage** - Ensure proper sanitization
2. **Use DOM manipulation** where possible instead of innerHTML
3. **Sanitize user input** with DOMPurify or similar
4. **Content Security Policy** - Ensure CSP headers prevent inline script execution

**Example Safe Pattern:**
```javascript
// Unsafe
element.innerHTML = userContent;

// Safe
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userContent);

// Safer - prefer DOM manipulation
const textNode = document.createTextNode(userContent);
element.appendChild(textNode);
```

### 3.2 Type Coercion Issues

**Finding:** Several uses of `.toDouble` on potentially untrusted data

**Locations:**
```scala
onward/app/business/massagedModels.scala:54
  val maybePrice = Try { withoutCommas(index.value.price).toDouble }.toOption

onward/app/business/massagedModels.scala:60
  val maybeChange = Try { withoutCommas(index.value.change.day).toDouble }.toOption
```

**Analysis:**
- Using `Try` is good (handles exceptions)
- However, no validation of numeric ranges
- Potential for unexpected values (NaN, Infinity)

**Recommendation:**
```scala
// Better
def parsePrice(value: String): Option[Double] = {
  Try { withoutCommas(value).toDouble }
    .toOption
    .filter(d => d.isFinite && d >= 0)
}
```

## 4. Code Duplication

### 4.1 Repeated Patterns

**Finding:** Date conversion logic repeated in multiple locations

**Example:**
```scala
common/app/model/content.scala:903
  "ratio" -> Try(JsNumber(img.width.toDouble / img.height.toDouble)).getOrElse(JsNumber(1))

common/app/model/content.scala:959
  "ratio" -> Try(JsNumber(img.width.toDouble / img.height.toDouble)).getOrElse(JsNumber(1))
```

**Recommendation:**
```scala
// Extract to helper method
def calculateAspectRatio(width: Int, height: Int): Double = {
  if (height == 0) 1.0
  else width.toDouble / height.toDouble
}

// Usage
"ratio" -> JsNumber(calculateAspectRatio(img.width, img.height))
```

### 4.2 Error Response Duplication

**Location:** `identity/app/idapiclient/responses/Error.scala:5`

**Issue:** Duplicate Error model exists in library and local code

**Recommendation:** Use library version consistently

## 5. Performance Issues

### 5.1 Inefficient Calculations

**Finding:** Football percentage calculations in view layer

**Location:** `sport/app/football/views/support.scala:63-64`
```scala
val homeD = home.toDouble
val totalD = (home + away).toDouble
```

**Issue:** Repeated conversions and calculations in view

**Recommendation:** Pre-calculate in model/controller layer

### 5.2 Metrics Recording

**Finding:** Metric recording may impact request latency

**Location:** `facia-press/app/frontpress/FapiFrontPress.scala:279,289`
```scala
FaciaPressMetrics.AllFrontsPressLatencyMetric.recordDuration(pressDuration.toDouble)
```

**Analysis:**
- Metrics are important for monitoring
- Should be asynchronous to avoid blocking

**Recommendation:** Ensure metrics recording is non-blocking

## 6. Deprecated Code

### 6.1 Pointless Controller

**Location:** `preview/app/controllers/FaviconController.scala:6`
```scala
/**
 * Pointless controller, only here to work around a bug in the Play routes compiler.
```

**Issue:** Workaround for old Play Framework bug (likely fixed in Play 3.0)

**Recommendation:** Verify if still needed, remove if possible

### 6.2 AWS SDK v1 References

**Status:** Migration to AWS SDK v2 appears complete (based on recent commits)

**Verification Needed:** Ensure no AWS SDK v1 dependencies remain

## 7. Test Coverage Gaps

### 7.1 Missing Tests

**Locations:**
- `identity/test/controllers/EditProfileControllerTest.scala:25` - Form validation tests missing
- Various TODO comments indicate incomplete test coverage

**Recommendation:**
- Audit test coverage for critical paths
- Add integration tests for user flows
- Property-based testing for complex logic

### 7.2 Test Data Quality

**Finding:** Test data recording system exists but may be outdated

**Location:** `common/test/recorder/`

**Recommendation:**
- Update test data recordings regularly
- Ensure test data represents current API responses

## 8. Build and Tooling Issues

### 8.1 Circular Dependencies

**Finding:** Circular dependency plugin configured in webpack

**Location:** `webpack.config.js`

**Issue:** Indicates potential circular dependencies in module graph

**Recommendation:**
- Identify and eliminate circular dependencies
- Use madge or similar tool to visualize dependency graph

### 8.2 TypeScript Configuration

**Finding:** Mixed indentation styles (tabs vs spaces)

**EditorConfig:** TypeScript uses tabs, JavaScript uses spaces

**Issue:** Potential inconsistency and merge conflicts

**Recommendation:** Standardize on one indentation style project-wide

## 9. Documentation Gaps

### 9.1 Incomplete Comments

**Finding:** Several TODOs without descriptions

**Example:** `onward/app/controllers/NavigationController.scala:56` - empty TODO

**Recommendation:**
- Add context to all TODO comments
- Include ticket numbers or GitHub issues
- Set target dates for completion

### 9.2 Missing API Documentation

**Finding:** Many public APIs lack Scaladoc/JSDoc

**Recommendation:**
- Document public APIs with examples
- Use Scaladoc for Scala code
- Use JSDoc for JavaScript/TypeScript

## 10. Recommendations Summary

### High Priority

1. **Security Audit**
   - Review all innerHTML usage for XSS vulnerabilities
   - Implement DOMPurify or similar sanitization
   - Audit comment/discussion features specifically

2. **Remove Console Logs**
   - Remove or conditionalize all console.log statements
   - Implement proper error reporting
   - Use structured logging

3. **GDPR Compliance**
   - Complete post-GDPR cleanup tasks
   - Verify consent management implementation

4. **Fix HTTP Violations**
   - Remove body from DELETE requests
   - Ensure proper HTTP method usage

### Medium Priority

5. **Complete TODOs**
   - Prioritize and complete outstanding TODOs
   - Remove obsolete TODO comments
   - Add context to remaining TODOs

6. **Improve Test Coverage**
   - Add missing form validation tests
   - Increase coverage for critical paths
   - Update test data recordings

7. **Reduce Code Duplication**
   - Extract repeated logic to helpers
   - Consolidate duplicate models
   - Share common utilities

8. **Type Safety Improvements**
   - Use typed country codes
   - Improve numeric validation
   - Strengthen domain models

### Low Priority

9. **Performance Optimization**
   - Move calculations out of view layer
   - Ensure async metrics recording
   - Profile hot paths

10. **Code Cleanup**
    - Remove deprecated code
    - Eliminate unused classes
    - Simplify complex logic

## 11. Positive Observations

Despite the issues noted above, the codebase demonstrates many strengths:

1. **Well-Structured:** Clear separation of concerns
2. **Comprehensive Testing:** Jest and ScalaTest frameworks in place
3. **Modern Tooling:** Up-to-date dependencies and build tools
4. **Performance-Focused:** Clear performance requirements and monitoring
5. **Security-Conscious:** CSP, HTTPS enforcement, security.txt
6. **Well-Documented:** Extensive documentation in /docs/
7. **Active Maintenance:** Recent commits show ongoing improvements
8. **Code Quality Tools:** ESLint, Prettier, Stylelint configured

## Conclusion

The Guardian Frontend is a mature, production-grade codebase with high overall quality. The issues identified are typical for a large-scale web application and do not indicate fundamental problems. The technical debt is manageable and well-documented through TODO comments.

**Recommended Action Plan:**
1. Address high-priority security and compliance issues immediately
2. Create tickets for medium-priority improvements
3. Schedule regular technical debt sprints for low-priority items
4. Maintain current high standards for new code

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Next Review:** Quarterly
