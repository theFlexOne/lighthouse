# Lighthouse Extension — Agent Handoff Summary

## Project Goal

Build a **custom Chrome extension primarily for the user's dad** that provides a safer, simpler, and increasingly customized browsing experience.

The extension should be modular so additional features can be added over time without making the interface complicated for the end user.

A major requirement is **remote/easy updating**: the developer should be able to publish updates that are automatically delivered to the dad's browser without requiring him to manually reinstall or manage the extension.

The extension may eventually become a general browser-assistance suite rather than exclusively a security extension.

## Target User / UX Philosophy

The primary user is an older, relatively nontechnical family member.

Design around:

- Minimal configuration by the end user.
- Features operating automatically in the background.
- Plain-language warnings rather than technical security terminology.
- Low-severity issues presented as unobtrusive notifications/toasts.
- Serious threats presented as an **interstitial/gate** requiring an explicit decision before proceeding.
- Avoid excessive warnings that could cause alert fatigue.
- Developer should be able to customize behavior remotely through extension updates.
- Potential future diagnostic/recording functionality so the user can capture what happened when he encounters an error or needs technical help.

## Initial Architecture Concept

Treat the extension as a collection of relatively independent modules:

```text
Lighthouse Extension
│
├── Security
│   ├── URL / Domain Analysis
│   ├── Phishing / Spoof Detection
│   ├── Email Analysis
│   └── Download Analysis
│
├── Privacy / Browsing
│   └── Ad / Tracker Blocking
│
├── Assistance
│   ├── Error Reporting
│   └── Activity / Action Recording
│
├── UI
│   ├── Toast Notifications
│   ├── Warning Interstitials
│   └── Extension Controls
│
└── Infrastructure
    ├── Configuration
    ├── State
    ├── Updating
    └── Logging
```

The exact architecture has **not yet been finalized**.

---

# 1. URL / Phishing Protection

One of the first major features should determine whether the current webpage appears trustworthy.

Important distinction:

### Known-malicious detection

Check the current URL/domain against threat-intelligence/blocklist sources containing known phishing, malware, or otherwise malicious URLs.

Public/free sources and services discussed include:

- Google Safe Browsing
- PhishTank
- OpenPhish
- VirusTotal

Do not rely exclusively on one source.

### Lookalike / spoof detection

Detect domains designed to resemble legitimate websites.

Example:

```text
facebook.com
```

versus something visually deceptive such as:

```text
faceb00k.com
```

Potential detection techniques include:

- Levenshtein/edit distance
- Fuzzy string matching
- Homoglyph detection
- Unicode/Punycode inspection
- Character substitutions such as `0` vs `O`
- Suspicious subdomains
- Unexpected TLDs
- Comparing domains against a database/list of popular legitimate websites
- Comparing the page's claimed identity with its actual origin

The extension could maintain a list of high-value legitimate domains such as:

```text
facebook.com
google.com
amazon.com
paypal.com
microsoft.com
```

and assign a similarity/risk score when another domain looks unusually similar.

Example conceptual result:

```ts
{
  expectedDomain: "facebook.com",
  actualDomain: "faceb00k-login.example",
  similarity: 0.91,
  risk: "high"
}
```

A major future design question is how to combine different signals into a single confidence/risk score.

---

# 2. Page-Level Phishing Analysis

Domain analysis alone isn't sufficient.

Potential webpage signals discussed include:

- Login forms
- Password inputs
- Form submission destinations
- Form actions pointing to unrelated domains
- Redirect behavior
- Suspicious JavaScript
- Hidden form fields
- Page content claiming to represent another company
- Links whose displayed destination differs from their actual destination
- Unexpected network requests
- Scripts intercepting form submissions

Particularly important concept:

**Form action destination**

If a page visually resembles Facebook but submits credentials somewhere unrelated to Facebook, that is a strong phishing indicator.

Future work should investigate how reliably a Chrome extension can observe:

- `submit` handlers
- `preventDefault()`
- JavaScript-driven form submission
- `fetch()`
- `XMLHttpRequest`
- dynamic form-action changes

without creating unacceptable performance overhead or breaking pages.

---

# 3. Email Security

The extension should eventually analyze emails as the dad opens them, particularly Gmail.

Potential checks include:

- Sender address
- Display-name vs actual-address mismatch
- `From`
- `Reply-To`
- suspicious `Reply-To` differences
- Links contained in the email
- Link text vs actual destination
- Lookalike domains
- Known-malicious URLs
- Attachments
- Attachment filenames/extensions
- suspicious requests for credentials/payment
- potentially other authentication/header information where accessible

Previous investigation covered obtaining the **actual email/EML data**, rather than relying exclusively on what Gmail visually renders.

Chrome's Identity API and Google/Gmail APIs are possible mechanisms to investigate for authenticated access.

Desired UX:

```text
Normal email
    ↓
No interruption

Minor suspicious indicators
    ↓
Small warning/toast

Strong phishing indicators
    ↓
Prominent warning

Very high confidence threat
    ↓
Gate/interstitial before dangerous action
```

Avoid simply labeling everything "safe" or "unsafe." A confidence/risk system is preferable.

---

# 4. Download Protection

Another potential security module is inspecting downloads before or during download.

### Direct download URL

When discussing URL reputation checks, the relevant URL is the **actual direct URL from which the file will be downloaded**.

Possible workflow:

```text
Download initiated
      ↓
Determine final/direct URL
      ↓
Check URL reputation
      ↓
Inspect HTTP metadata
      ↓
Potentially inspect file/hash
      ↓
Risk assessment
      ↓
Allow / Warn / Gate
```

### HTTP HEAD requests

JavaScript's built-in `fetch()` can request only response headers:

```ts
const response = await fetch(url, {
  method: "HEAD"
});

const headers = response.headers;
```

`response.headers` is a native `Headers` object.

Useful fields can include:

```text
Content-Type
Content-Length
Content-Disposition
ETag
Last-Modified
```

Important limitation:

**HTTP headers are metadata supplied by the server. They are not the file's actual bytes and cannot prove that the file is safe.**

Servers may also reject `HEAD`, return misleading metadata, redirect, or behave differently for `GET`.

### Inspecting actual bytes

To inspect file contents, retrieve binary data:

```ts
const response = await fetch(url);
const buffer = await response.arrayBuffer();
const bytes = new Uint8Array(buffer);
```

Binary bytes can then be represented as:

- hexadecimal
- Base64
- raw byte arrays

The user specifically discussed **Base64**, not "Base4."

For malware inspection, Base64 itself doesn't reveal anything special; it is merely an encoding of the same bytes.

More useful analysis includes:

- file signatures / magic numbers
- claimed MIME type vs actual file type
- filename extension vs actual file type
- cryptographic hash
- reputation lookup of the hash
- antivirus/malware scanning

Example:

```text
download.exe
    ↓
SHA-256
    ↓
known malware/reputation database
```

Cloud malware/reputation services previously discussed include VirusTotal and MetaDefender. Availability, quotas, licensing, and extension suitability should be verified before implementation.

---

# 5. Ad / Tracker Blocking

Ad blocking is a possible secondary module.

The user is interested in potentially implementing their **own blocking layer using existing filter lists**, rather than writing all filtering intelligence from scratch.

Relevant concept:

### EasyList

EasyList is primarily a **filter-rule list**, not itself a complete ad blocker.

A blocker generally needs to:

1. Obtain/compile rules.
2. Match browser requests against network rules.
3. Block applicable requests.
4. Apply cosmetic filtering rules to pages.
5. Potentially handle dynamic DOM changes.

For modern Chrome extensions, investigate **Manifest V3 `declarativeNetRequest`** as the primary network-blocking mechanism rather than assuming unrestricted blocking through legacy `webRequest`.

### Cosmetic filtering

Ad blockers frequently **hide** page elements rather than necessarily deleting them.

Example conceptual rule:

```css
.ad-container {
    display: none !important;
}
```

More sophisticated cosmetic filtering may require DOM inspection.

### Performance considerations

Filter lists can contain tens of thousands of rules.

Avoid doing something equivalent to:

```ts
for (const request of everyRequest) {
    for (const rule of everyRule) {
        test(request, rule);
    }
}
```

Relevant optimization concepts:

- browser-native declarative rules
- indexed rules
- compiled patterns
- domain-specific rule buckets
- caching
- minimizing DOM scans
- `MutationObserver` rather than repeated polling

---

# 6. Ad-Blocker Detection Research

The user also asked how websites determine whether an ad blocker is active.

Typical mechanisms include:

- creating bait elements with names such as `ad`, `ads`, or `banner`
- attempting to load known advertising resources
- testing whether those resources fail
- checking whether bait elements become hidden
- measuring dimensions such as `offsetHeight`
- checking computed CSS styles
- observing whether expected advertising scripts execute

Potential project use:

The extension could potentially identify pages actively performing ad-block detection, although this is not currently a core requirement.

---

# 7. Webpage Inspection / Debugging

Tools discussed for investigating how webpages behave:

- Chrome DevTools
- Firefox Developer Tools
- Fiddler
- Charles Proxy
- Burp Suite
- uBlock Origin's logger

"Monitoring scripts" means observing things such as:

- which JavaScript executes
- network requests triggered by scripts
- DOM changes
- event handlers
- function call stacks
- execution flow

### Finding JavaScript triggered by a button

Useful Chrome DevTools techniques:

**Elements → Event Listeners**

Inspect the element and view registered handlers.

**Sources → Event Listener Breakpoints → Mouse → click**

Enable a click breakpoint and then click the target.

Chrome pauses JavaScript execution when the click handler executes.

The **Call Stack** then reveals the functions involved.

This is generally more reliable than merely searching source files for:

```js
addEventListener("click", ...)
```

because modern applications frequently use:

- frameworks
- delegated event handlers
- bundled/minified JavaScript
- dynamically registered handlers

For a selected DOM element, DevTools also provides useful console inspection capabilities such as examining listeners associated with the element.

---

# 8. Diagnostic / Help Recording

A future major feature should help the developer understand problems the dad encounters.

Conceptually:

```text
"Something went wrong"
        ↓
Dad presses one simple button
        ↓
Extension records useful diagnostic context
        ↓
Developer can inspect it later
```

Potential information:

- URL
- timestamp
- browser/extension version
- recent navigation
- errors
- console errors where accessible
- failed network requests where accessible
- screenshot
- user-entered description
- recent actions
- extension decisions/warnings

Potentially:

```text
Help me with this
```

could begin a short recording session.

Privacy must be designed deliberately. Do **not** casually record:

- passwords
- authentication tokens
- form contents
- credit-card information
- private messages
- arbitrary browsing history

A privacy-safe event log is preferable to unrestricted surveillance/session recording.

---

# 9. Warning System

Use a graded response rather than treating every detection equally.

Potential model:

```text
0–29    Normal
30–49   Informational
50–69   Caution
70–89   Warning
90–100  Critical
```

Example signals:

```text
Known malicious URL             +100
Known malicious file hash       +100
Strong lookalike domain          +50
Login page on lookalike domain   +30
Suspicious form destination      +40
Reply-To mismatch                +15
Suspicious attachment            +30
```

These numbers are conceptual only and should **not** be treated as finalized security thresholds.

UI mapping could be:

```text
LOW
No UI

MODERATE
Toast

HIGH
Persistent warning

CRITICAL
Interstitial/gate
```

A critical principle for future implementation:

**Do not present "no threat detected" as proof that something is safe.**

Prefer language such as:

> No known threats were detected.

rather than:

> This website is safe.

---

# 10. Update Strategy

The extension needs to update automatically for the dad.

The most straightforward conventional solution is distribution through the **Chrome Web Store**, which gives Chrome a managed extension update mechanism.

The developer previously expressed interest in sharing an extension with only one person while still retaining automatic updates, so alternative private/self-hosted deployment strategies may also be investigated.

Do not assume a deployment mechanism until current Chrome extension distribution restrictions are verified.

---

# 11. Likely Technical Stack

Developer preference/background strongly favors:

```text
TypeScript
Chrome Extension
Manifest V3
```

Likely structure:

```text
src/
├── background/
├── content/
├── security/
│   ├── urls/
│   ├── phishing/
│   ├── email/
│   └── downloads/
├── blocking/
├── diagnostics/
├── notifications/
├── storage/
├── config/
└── shared/
```

Potential Chrome APIs to investigate:

```text
chrome.runtime
chrome.tabs
chrome.storage
chrome.identity
chrome.declarativeNetRequest
chrome.downloads
chrome.notifications
chrome.scripting
```

Permissions should be kept as narrow as practical.

---

# 12. Development Priorities

Recommended initial order:

1. **Extension shell**
   - Manifest V3
   - TypeScript
   - background service worker
   - content script
   - configuration/state
   - simple notification system

2. **Current-domain analysis**
   - normalize URLs
   - parse registrable domains correctly
   - trusted-domain database
   - fuzzy/lookalike detection
   - Unicode/homoglyph detection

3. **Threat-list integration**
   - known malicious URL checks
   - caching
   - graceful offline behavior

4. **Page phishing heuristics**
   - login detection
   - form destinations
   - suspicious links
   - page identity vs domain

5. **Risk engine**
   - combine independent signals
   - explain why something was flagged

6. **Warning UI**
   - toast
   - persistent warning
   - gate/interstitial

7. **Gmail/email module**

8. **Download inspection**

9. **Diagnostic/help-recording system**

10. **Ad/tracker blocking**

11. Additional dad-specific browser customization.

---

# Important Project Principle

This should not become a single giant "is this safe?" function.

Prefer independent detectors:

```ts
analyzeDomain()
checkThreatIntel()
analyzeLoginPage()
analyzeForms()
analyzeEmail()
analyzeDownload()
```

returning structured findings such as:

```ts
interface SecurityFinding {
  source: string;
  category: string;
  severity: number;
  confidence: number;
  message: string;
  evidence?: unknown;
}
```

A central risk engine can then combine findings and decide what UI response is appropriate.

This makes the extension easier to test, update, explain, and expand.

## Current State

The project is still in the **architecture/research phase**. No implementation should be assumed to exist yet.

The immediate next useful design task is to formalize the **security architecture**, particularly:

**signals → findings → risk assessment → user intervention**

while keeping the system modular enough to incorporate email security, download protection, diagnostics, ad blocking, and future customized browser-assistance features.