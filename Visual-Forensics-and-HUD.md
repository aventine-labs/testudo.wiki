# Visual Error Forensics & HUD (`$T.visual`)

When automated tests fail on headless CI, screenshots frequently capture a generic webpage without showing which specific element failed or why. 

The Testudo Visual Forensics Engine highlights the failing element in glowing neon red, centers the viewport, and renders a floating character-diff HUD. Crucially, it does this **without mutating the component DOM**, preventing React hydration crashes.

---

## 1. Two-Mode Non-Destructive Highlighting

Injecting `<mark>` tags or modifying `innerHTML` inside reactive frameworks destroys component state and crashes hydration. Testudo uses two non-destructive modes:

### Mode A: Input Mode (Inputs & Textareas)
For `<input>` and `<textarea>` elements:
1. Testudo creates an off-screen mirror `<div>` styled with the exact computed font family, font size, line height, letter spacing, padding, and borders of the target input.
2. The input's text is partitioned into text nodes up to the diff divergence index.
3. Native `Range.getBoundingClientRect()` measures the precise relative pixel offset of the diverging character inside the mirror div.
4. An absolute-positioned ghost overlay (`data-testudo-overlay`) is placed directly over the input at the exact character coordinates with yellow background and dashed red outline.
5. The mirror div is destroyed immediately. The input element itself is never touched.

### Mode B: Read Mode (Paragraphs, Headings, Tables)
For standard text nodes (`<p>`, `<td>`, `<span>`):
1. Testudo creates a native `Range` object spanning the exact diverging character index (`range.setStart` and `range.setEnd`).
2. `range.getBoundingClientRect()` extracts the sub-pixel coordinate box.
3. An overlay div is rendered over the character box.

---

## 2. Dynamic Web Font Swap Race Mitigation

In modern web applications (e.g. Next.js with Google Fonts), web fonts often load asynchronously after initial page render. If a test measures text coordinates while a fallback font is rendered, the highlight will misalign by 1 to 3 pixels once the custom font swaps in.

Testudo mitigates this race condition through two layers:
1. `await document.fonts.ready` before initial measurement.
2. An event listener on `document.fonts.addEventListener('loadingdone', ..., { once: true })` that automatically re-calculates the ghost overlay if a late web font finishes loading.

---

## 3. SPA Navigation & Orphan Overlay Cleanup

In Single Page Applications (Next.js, Remix, Vite), navigating to another route via `router.push()` does not trigger a full page reload. Left unmanaged, visual overlays from a previous assertion would remain orphaned on screen.

Testudo prevents orphaned overlays:
1. `cleanup()` automatically strips all existing overlays before creating a new one.
2. A `MutationObserver` on `document.body` monitors the target element:
```javascript
const observer = new MutationObserver(() => {
  if (!document.body.contains(element)) {
    this.cleanup();
  }
});
observer.observe(document.body, { childList: true, subtree: true });
```
If the host element is removed from the DOM during a client-side route transition, all Testudo overlays are purged instantly.

---

## 4. Glowing Neon Red Outline & Auto-Centering

```javascript
import { visual } from '@aventine/testudo';

await visual.highlightError('#submit-button', {
  message: 'Payment Button Not Interactive',
  expected: 'Pay Now ($1,250.00)',
  actual: 'Processing...',
  color: '#EF4444',
  autoScroll: true
});
```

When called:
* The browser viewport smoothly centers on the offending element using `scrollIntoView({ block: 'center', inline: 'center' })`.
* A high-contrast glowing neon outline (`3px solid #EF4444` with box-shadow glow) highlights the element.
* A floating HUD badge appears above the element detailing the exact failure and character difference.

---

## 5. Multi-Cell Financial Calculus Forensics (`$T.calc`)

In institutional trading, accounting ledgers, and prime brokerage blotters, final balances depend on multiple contributing cells. When validating an equation across multiple table cells ($A + B - C - D \ne \text{Total}$), turning every cell red creates cognitive confusion and alert fatigue.

Testudo highlights each operand with distinct, non-colliding colors so the mathematical audit trail is clear at a glance:

![Testudo Multi-Cell Calculus Forensics](https://raw.githubusercontent.com/aventine-labs/testudo/main/assets/screenshots/testudo_fintech_full_settlement_screengrab.png)

### Operand Color Mapping
* **Operand [A] Principal**: Electric Cyan (`#38BDF8`).
* **Operand [B] Accrued Interest (+)**: Vibrant Amber (`#F59E0B`).
* **Operand [C] Clearing Fee (-)**: Neon Purple (`#C084FC`).
* **Operand [D] Withholding Tax (-)**: Emerald Green (`#34D399`).
* **Target Live Balance**: Pulsing Crimson (`#F43F5E`) with micro-magnified character-by-character diff callout.

---

## 6. Automated High-DPI Screengrab Cropping in Test Reports

When automated tests fail in CI, engineers do not want to download a giant 1920x1080 screenshot and squint to find where the failure occurred.

Testudo automatically computes the **bounding box union** of all participating operand cells plus the floating diff card, and clips the screenshot directly to the region of interest:

![Testudo Tight Calculus Crop](https://raw.githubusercontent.com/aventine-labs/testudo/main/assets/screenshots/testudo_calculus_tight_crop.png)

### How Native JavaScript Cropping Works

You do not need heavy native image processing libraries. Modern JavaScript and Playwright handle this natively:

#### 1. Playwright / Puppeteer Native Clip Box
Playwright has native coordinate clipping built into `page.screenshot()`:

```typescript
// Testudo computes the bounding box union of all equation operands:
const rects = await Promise.all([
  page.locator('#cell-principal').boundingBox(),
  page.locator('#cell-interest').boundingBox(),
  page.locator('#cell-fee').boundingBox(),
  page.locator('#cell-tax').boundingBox(),
  page.locator('#cell-live-balance').boundingBox(),
  page.locator('.testudo-diff-zoom').boundingBox()
]);

const unionClip = computeBoundingUnion(rects, { padding: 16 });

// Capture ONLY the participating cells and HUD:
await page.screenshot({
  path: 'test-results/calculus-divergence-crop.png',
  clip: unionClip
});
```

#### 2. Native In-Browser Canvas (Zero Dependencies)
In pure browser environments, Testudo uses `OffscreenCanvas` and `createImageBitmap` to crop any bounding box and export a Base64 data URL (`data:image/png;base64,...`) in microseconds.

#### 3. Enterprise Reporting Embedding
* **GitHub Actions Step Summary**: Embedded directly into `$GITHUB_STEP_SUMMARY` as a razor-sharp Markdown image.
* **HTML Test Reports**: Attached to the failed assertion step in Playwright, Jest, or Vitest HTML reports.
* **SIEM / Slack / Splunk Webhooks**: Small enough (< 45 KB) to attach directly to on-call alert cards so engineers can inspect the floating-point drift on mobile without opening a laptop.

---

## 7. Live Interactive Demo

The repository contains a standalone, zero-dependency interactive demonstration blotter:

* **File Location**: [`demo/fintech_settlement.html`](https://github.com/aventine-labs/testudo/blob/main/demo/fintech_settlement.html)
* **Direct Inspection**: Clone the repository and double-click `demo/fintech_settlement.html` in any browser (Chrome, Firefox, Safari, Edge).
* **CLI Launch**:
```bash
git clone https://github.com/aventine-labs/testudo.git
cd testudo
# Open demo in default browser
open demo/fintech_settlement.html    # macOS
xdg-open demo/fintech_settlement.html # Linux
start demo/fintech_settlement.html    # Windows
```

---

## 8. API Reference

### Signature
```typescript
interface VisualErrorOptions {
  message?: string;
  expected?: string;
  actual?: string;
  color?: string;
  autoScroll?: boolean;
}

class TestudoVisual {
  highlightError(
    elementOrSelector: string | HTMLElement,
    options?: VisualErrorOptions
  ): Promise<{ diff: CharDiffResult | null }>;

  cleanup(): void;
}
```
