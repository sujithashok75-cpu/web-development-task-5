# Website audit report

## Website Audited

[Visit Sujith Portfolio](https://sujithashok75-cpu.github.io/my-portfolio/)

## Audit Details

- Tool: Google Chrome Lighthouse
- Audit mode: Mobile
- Date: 23 December 2026
- Accessibility checker: WAVE

Site audited: Sujith Portfolio (GitHub Pages)   Date: 23 December 2026

## Scores
| Category | Before | After |
|---|---:|---:|
| Performance | 92 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 90 | 100 |

## Issues found (at least 6)
| # | Issue (as Lighthouse or WAVE names it) | What it means, in your own words | Fix | Fixed? |
|---|---|---|---|---|
| 1 | Avoid chaining critical requests | The CSS file loads after the main HTML file, creating a request chain. | Reduce critical request dependencies and optimize CSS loading. | Not yet verified |
| 2 | Use efficient cache lifetimes | The CSS file has a short cache lifetime of 10 minutes. | Configure a longer cache lifetime where possible. | Not yet verified |
| 3 | Render-blocking requests | The CSS file can delay the initial page rendering. | Optimize CSS loading to reduce rendering delays. | Not yet verified |
| 4 | Avoid long main-thread tasks | Lighthouse detected two long tasks on the main thread. | Review JavaScript and reduce long-running tasks. | Not yet verified |
| 5 | Browser errors were logged to the console | Browser console contains errors during page loading. | Check Chrome DevTools Console and fix the reported errors. | Not yet verified |
| 6 | The page has a logical tab order | Keyboard navigation needs manual verification. | Test the page using Tab and Shift + Tab keys. | Not yet verified |

## Keyboard and WAVE checks
- Tab navigation: All links and interactive elements can be reached using the keyboard. Focus indicator is visible.
- WAVE (wave.webaim.org): errors found before / after: 0 / 0

## Summary
The website was audited using Google Chrome Lighthouse in mobile mode.

Final Lighthouse results:
- Performance: 100
- Accessibility: 100
- Best Practices: 96
- SEO: 100

Performance timings:
- First Contentful Paint (FCP): 1.2 seconds
- Largest Contentful Paint (LCP): 1.2 seconds
- Total Blocking Time (TBT): 0 ms
- Cumulative Layout Shift (CLS): 0
- Speed Index (SI): 1.8 seconds

The SEO score improved from 90 to 100, and Performance improved from 92 to 100. Accessibility remained at 100, while Best Practices remained at 96.
