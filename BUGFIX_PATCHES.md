# Guardian Frontend - Bug Fix Patches

This document contains patches for identified bugs and code quality issues.

## Patch 1: Remove Console.log from Production Code

### Issue
Multiple console.log statements found in production code that should be removed or conditionalized.

### Affected Files
- `static/src/javascripts/boot.js`
- `static/src/javascripts/bootstraps/standard/atoms.js`
- `static/src/javascripts/lib/robust.ts`
- `static/src/javascripts/projects/commercial/detect-adblock.ts`

### Solution
Create a debug logger utility that conditionally logs based on environment.

**File: `static/src/javascripts/lib/debug-logger.ts`** (NEW FILE)

```typescript
/**
 * Debug logger utility
 * Only logs in development or when debug mode is enabled
 */

const isDebugMode = (): boolean => {
    if (typeof window === 'undefined') return false;

    // Check if debug switch is enabled
    const config = (window as any).guardian?.config;
    if (config?.switches?.debugMode) return true;

    // Check if in development environment
    if (config?.page?.isDev) return true;

    return false;
};

export const debugLog = (...args: any[]): void => {
    if (isDebugMode()) {
        console.log('[Guardian Debug]', ...args);
    }
};

export const debugWarn = (...args: any[]): void => {
    if (isDebugMode()) {
        console.warn('[Guardian Debug]', ...args);
    }
};

export const debugError = (...args: any[]): void => {
    if (isDebugMode()) {
        console.error('[Guardian Debug]', ...args);
    }
};

// Always log errors to Sentry in production
export const reportError = (error: Error, context?: Record<string, any>): void => {
    if (isDebugMode()) {
        console.error('[Guardian Error]', error, context);
    }

    // Import Sentry/Raven for production error reporting
    if (typeof window !== 'undefined' && (window as any).Raven) {
        (window as any).Raven.captureException(error, { extra: context });
    }
};
```

**Usage Example:**

```typescript
// Before (in boot.js, atoms.js, etc.)
console.log('Bootstrapping application');

// After
import { debugLog } from 'lib/debug-logger';
debugLog('Bootstrapping application');
```

---

## Patch 2: Fix HTTP DELETE with Body Issue

### Issue
HTTP DELETE request incorrectly includes a request body, violating HTTP standards.

**Location:** `identity/app/idapiclient/IdApiClient.scala:275`

### Current Code
```scala
.withBody(body.getOrElse("")) // FIXME: DELETE should not have a body
```

### Patch

**File: `identity/app/idapiclient/IdApiClient.scala`**

```diff
- def delete(url: String, headers: List[(String, String)], body: Option[String] = None): Future[Response] = {
-   val request = wsClient
-     .url(url)
-     .withHttpHeaders(headers: _*)
-     .withBody(body.getOrElse("")) // FIXME: DELETE should not have a body
-   request.delete()
- }

+ def delete(url: String, headers: List[(String, String)]): Future[Response] = {
+   wsClient
+     .url(url)
+     .withHttpHeaders(headers: _*)
+     .delete()
+ }
+
+ // If body is truly needed (non-standard), use POST or PUT instead
+ def deleteWithBody(url: String, headers: List[(String, String)], body: String): Future[Response] = {
+   // Log warning about non-standard DELETE with body
+   logger.warn(s"Using DELETE with body for $url - consider using POST instead")
+   wsClient
+     .url(url)
+     .withHttpHeaders(headers: _*)
+     .withBody(body)
+     .delete()
+ }
```

**Migration Guide:**
1. Update all callers of `delete()` to remove body parameter
2. If body is genuinely needed, use `deleteWithBody()` or change to POST/PUT
3. Coordinate with API team to determine correct HTTP method

---

## Patch 3: Consolidate Duplicate Error Model

### Issue
Duplicate Error model exists in local code and library.

**Location:** `identity/app/idapiclient/responses/Error.scala`

### Current Code
```scala
/** FIXME: This seems to be exactly the same as com.gu.identity.model.Error
    from identity-request library. Is this only
```

### Patch

**File: `identity/app/idapiclient/responses/Error.scala`**

```diff
- package idapiclient.responses
-
- /** FIXME: This seems to be exactly the same as com.gu.identity.model.Error
-     from identity-request library. Is this only
- case class Error(message: String, description: String, context: Option[String] = None)

+ package idapiclient.responses
+
+ // Use the canonical Error model from identity-request library
+ // to avoid duplication and ensure consistency
+ import com.gu.identity.model.{Error => IdentityError}
+
+ // Type alias for backwards compatibility during migration
+ @deprecated("Use com.gu.identity.model.Error directly", "2025-11-17")
+ type Error = IdentityError
+
+ object Error {
+   // Companion object for backwards compatibility
+   @deprecated("Use com.gu.identity.model.Error directly", "2025-11-17")
+   def apply(message: String, description: String, context: Option[String] = None): IdentityError = {
+     IdentityError(message, description, context)
+   }
+ }
```

**Migration Steps:**
1. Apply patch to create type alias
2. Update imports across codebase: `import com.gu.identity.model.Error`
3. Remove deprecated type alias in next major version

---

## Patch 4: Add Type Safety for Country Codes

### Issue
Country codes use weak typing (strings), should use typed enum.

**Location:** `facia/app/agents/MostViewedAgent.scala:16`

### Current Code
```scala
// todo: better typing for country codes
```

### Patch

**File: `common/app/model/CountryCode.scala`** (NEW FILE)

```scala
package model

sealed trait CountryCode {
  def code: String
  def name: String
}

object CountryCode {
  case object UK extends CountryCode {
    val code = "UK"
    val name = "United Kingdom"
  }

  case object US extends CountryCode {
    val code = "US"
    val name = "United States"
  }

  case object AU extends CountryCode {
    val code = "AU"
    val name = "Australia"
  }

  case object International extends CountryCode {
    val code = "international"
    val name = "International"
  }

  val all: Set[CountryCode] = Set(UK, US, AU, International)

  def fromString(code: String): Option[CountryCode] = {
    all.find(_.code.equalsIgnoreCase(code))
  }

  def fromStringOrInternational(code: String): CountryCode = {
    fromString(code).getOrElse(International)
  }
}
```

**Usage in `facia/app/agents/MostViewedAgent.scala`:**

```diff
+ import model.CountryCode
+ import model.CountryCode._

- def getCountryName(code: String): String = code match {
-   case "UK" => "uk"
-   case "US" => "us"
-   case "AU" => "au"
-   case International => "international" // todo: check this
- }

+ def getCountryName(code: CountryCode): String = code match {
+   case UK => "uk"
+   case US => "us"
+   case AU => "au"
+   case International => "international"
+ }
```

---

## Patch 5: Improve Numeric Parsing with Validation

### Issue
Numeric parsing lacks validation for edge cases (NaN, Infinity, negative values).

**Location:** `onward/app/business/massagedModels.scala:54,60`

### Current Code
```scala
val maybePrice = Try { withoutCommas(index.value.price).toDouble }.toOption
val maybeChange = Try { withoutCommas(index.value.change.day).toDouble }.toOption
```

### Patch

**File: `common/app/model/NumberUtils.scala`** (NEW FILE)

```scala
package model

import scala.util.Try

object NumberUtils {
  /**
   * Parse a string to a valid, finite Double
   *
   * @param value String to parse
   * @param min Optional minimum value (inclusive)
   * @param max Optional maximum value (inclusive)
   * @return Some(Double) if valid, None otherwise
   */
  def parseDouble(
    value: String,
    min: Option[Double] = None,
    max: Option[Double] = None
  ): Option[Double] = {
    Try { value.trim.toDouble }
      .toOption
      .filter(d => d.isFinite) // Reject NaN and Infinity
      .filter(d => min.forall(d >= _))
      .filter(d => max.forall(d <= _))
  }

  /**
   * Parse a price string (removes commas, validates positive)
   */
  def parsePrice(value: String): Option[Double] = {
    val withoutCommas = value.replaceAll(",", "")
    parseDouble(withoutCommas, min = Some(0.0))
  }

  /**
   * Parse a percentage change (validates range -100 to infinity)
   */
  def parsePercentageChange(value: String): Option[Double] = {
    val withoutCommas = value.replaceAll(",", "")
    parseDouble(withoutCommas, min = Some(-100.0))
  }
}
```

**Usage in `onward/app/business/massagedModels.scala`:**

```diff
+ import model.NumberUtils

  case class MassagedIndex(
    name: String,
    price: Option[Double],
    change: Option[Double]
  )

  object MassagedIndex {
    def fromIndex(index: Index): MassagedIndex = {
-     val maybePrice = Try { withoutCommas(index.value.price).toDouble }.toOption
-     val maybeChange = Try { withoutCommas(index.value.change.day).toDouble }.toOption
+     val maybePrice = NumberUtils.parsePrice(index.value.price)
+     val maybeChange = NumberUtils.parsePercentageChange(index.value.change.day)

      MassagedIndex(
        name = index.name,
        price = maybePrice,
        change = maybeChange
      )
    }
  }
```

---

## Patch 6: Extract Aspect Ratio Calculation

### Issue
Image aspect ratio calculation duplicated in multiple places.

**Locations:**
- `common/app/model/content.scala:903`
- `common/app/model/content.scala:959`

### Current Code
```scala
"ratio" -> Try(JsNumber(img.width.toDouble / img.height.toDouble)).getOrElse(JsNumber(1))
```

### Patch

**File: `common/app/model/ImageUtils.scala`** (NEW FILE)

```scala
package model

object ImageUtils {
  /**
   * Calculate aspect ratio for an image
   *
   * @param width Image width in pixels
   * @param height Image height in pixels
   * @return Aspect ratio as width/height, defaults to 1.0 for invalid dimensions
   */
  def calculateAspectRatio(width: Int, height: Int): Double = {
    if (height <= 0 || width <= 0) {
      1.0 // Default square aspect ratio for invalid dimensions
    } else {
      width.toDouble / height.toDouble
    }
  }

  /**
   * Determine orientation from aspect ratio
   */
  sealed trait Orientation
  case object Landscape extends Orientation
  case object Portrait extends Orientation
  case object Square extends Orientation

  def getOrientation(width: Int, height: Int): Orientation = {
    val ratio = calculateAspectRatio(width, height)
    if (ratio > 1.1) Landscape
    else if (ratio < 0.9) Portrait
    else Square
  }
}
```

**Usage in `common/app/model/content.scala`:**

```diff
+ import model.ImageUtils

  // Line 903 and 959
- "ratio" -> Try(JsNumber(img.width.toDouble / img.height.toDouble)).getOrElse(JsNumber(1))
+ "ratio" -> JsNumber(ImageUtils.calculateAspectRatio(img.width, img.height))
```

---

## Patch 7: Add Missing Test for Form Validation

### Issue
Form validation tests missing for EditProfileController.

**Location:** `identity/test/controllers/EditProfileControllerTest.scala:25`

### Patch

**File: `identity/test/controllers/EditProfileControllerTest.scala`**

```scala
// Add to existing test file

class EditProfileControllerTest extends PlaySpec with GuiceOneAppPerTest {

  // ... existing tests ...

  "EditProfileController form validation" should {
    "reject invalid email addresses" in {
      val invalidEmails = Seq(
        "notanemail",
        "@example.com",
        "user@",
        "user @example.com",
        "user@.com"
      )

      invalidEmails.foreach { email =>
        val formData = Map("email" -> email)
        val result = controller.saveProfile()(
          FakeRequest().withFormUrlEncodedBody(formData.toSeq: _*)
        )

        status(result) mustBe BAD_REQUEST
        contentAsString(result) must include("Invalid email")
      }
    }

    "accept valid email addresses" in {
      val validEmails = Seq(
        "user@example.com",
        "user.name@example.co.uk",
        "user+tag@example.com"
      )

      validEmails.foreach { email =>
        val formData = Map("email" -> email)
        val result = controller.saveProfile()(
          FakeRequest().withFormUrlEncodedBody(formData.toSeq: _*)
        )

        status(result) must not be BAD_REQUEST
      }
    }

    "reject display names that are too short" in {
      val formData = Map("displayName" -> "a")
      val result = controller.saveProfile()(
        FakeRequest().withFormUrlEncodedBody(formData.toSeq: _*)
      )

      status(result) mustBe BAD_REQUEST
      contentAsString(result) must include("Display name too short")
    }

    "reject display names that are too long" in {
      val formData = Map("displayName" -> ("a" * 256))
      val result = controller.saveProfile()(
        FakeRequest().withFormUrlEncodedBody(formData.toSeq: _*)
      )

      status(result) mustBe BAD_REQUEST
      contentAsString(result) must include("Display name too long")
    }

    "sanitize HTML in form fields" in {
      val maliciousInput = "<script>alert('xss')</script>"
      val formData = Map("displayName" -> maliciousInput)

      val result = controller.saveProfile()(
        FakeRequest().withFormUrlEncodedBody(formData.toSeq: _*)
      )

      // Ensure HTML is escaped or stripped
      contentAsString(result) must not include("<script>")
    }

    "populate form fields with existing user data" in {
      val user = User(
        id = "123",
        email = "user@example.com",
        displayName = Some("Test User")
      )

      val result = controller.editProfile()(
        FakeRequest().withSession("user" -> user.id)
      )

      status(result) mustBe OK
      val content = contentAsString(result)
      content must include(user.email)
      content must include("Test User")
    }
  }
}
```

---

## Patch 8: Add DOMPurify for XSS Protection

### Issue
Multiple uses of innerHTML without sanitization create XSS vulnerabilities.

### Solution
Integrate DOMPurify library and create safe HTML insertion utility.

**Step 1: Add DOMPurify dependency**

**File: `package.json`**

```diff
  "dependencies": {
+   "dompurify": "^3.0.6",
+   "@types/dompurify": "^3.0.5",
    // ... other dependencies
  }
```

**Step 2: Create safe HTML utility**

**File: `static/src/javascripts/lib/safe-html.ts`** (NEW FILE)

```typescript
import DOMPurify from 'dompurify';

/**
 * Configuration for DOMPurify
 */
const PURIFY_CONFIG = {
    // Allow common HTML tags
    ALLOWED_TAGS: [
        'b', 'i', 'em', 'strong', 'u', 'a', 'p', 'br',
        'ul', 'ol', 'li', 'blockquote', 'h1', 'h2', 'h3',
        'h4', 'h5', 'h6', 'span', 'div'
    ],
    ALLOWED_ATTR: ['href', 'title', 'class', 'id'],
    // Prevent data URIs and javascript: URIs
    ALLOW_DATA_ATTR: false,
    ALLOW_UNKNOWN_PROTOCOLS: false,
};

/**
 * Sanitize HTML string to prevent XSS attacks
 *
 * @param dirty Untrusted HTML string
 * @param config Optional DOMPurify configuration
 * @returns Sanitized HTML string safe for insertion
 */
export const sanitizeHtml = (
    dirty: string,
    config: any = PURIFY_CONFIG
): string => {
    return DOMPurify.sanitize(dirty, config);
};

/**
 * Safely set innerHTML with automatic sanitization
 *
 * @param element Target element
 * @param html HTML string to insert
 * @param config Optional DOMPurify configuration
 */
export const setSafeInnerHTML = (
    element: HTMLElement,
    html: string,
    config: any = PURIFY_CONFIG
): void => {
    element.innerHTML = sanitizeHtml(html, config);
};

/**
 * Create element from HTML string with sanitization
 *
 * @param html HTML string
 * @param config Optional DOMPurify configuration
 * @returns Sanitized element
 */
export const createSafeElement = (
    html: string,
    config: any = PURIFY_CONFIG
): HTMLElement => {
    const wrapper = document.createElement('div');
    wrapper.innerHTML = sanitizeHtml(html, config);
    return wrapper.firstElementChild as HTMLElement;
};
```

**Step 3: Update comment-box.js to use safe HTML**

**File: `static/src/javascripts/projects/common/modules/discussion/comment-box.js`**

```diff
+ import { setSafeInnerHTML } from 'lib/safe-html';

  function renderComment(commentHtml) {
-   element.innerHTML = commentHtml;
+   setSafeInnerHTML(element, commentHtml);
  }
```

---

## Implementation Priority

1. **Immediate (Security):**
   - Patch 8: Add DOMPurify for XSS protection
   - Patch 2: Fix HTTP DELETE with body

2. **High Priority:**
   - Patch 1: Remove console.log from production
   - Patch 7: Add form validation tests
   - Patch 5: Improve numeric parsing

3. **Medium Priority:**
   - Patch 3: Consolidate duplicate Error model
   - Patch 4: Add type safety for country codes
   - Patch 6: Extract aspect ratio calculation

## Testing Checklist

For each patch:
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing in dev environment
- [ ] Code review completed
- [ ] Documentation updated
- [ ] Deployed to CODE environment
- [ ] Smoke tested in CODE
- [ ] Deployed to PROD

## Rollback Plan

If issues arise after deployment:
1. Identify problematic patch
2. Revert commit via Riff-Raff rollback
3. Create hotfix if needed
4. Reassess patch approach

---

**Document Version:** 1.0
**Created:** 2025-11-17
**Status:** Proposed patches - awaiting review and implementation
