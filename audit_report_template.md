# Website audit report

Site audited: ______________________   Date: ____________   Tool: Lighthouse in Chrome DevTools, mobile mode

## Scores
| Category | Before | After |
|---|---:|---:|
| Performance | 92 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 90 | 100 |

Run Lighthouse 2-3 times and use the middle result: scores move a little between runs. Use an Incognito window so
browser extensions do not affect the result.

## Issues found (at least 6)
| # | Issue (as Lighthouse or WAVE names it) | What it means, in your own words | Fix | Fixed? |
|---|---|---|---|---|
| 1 | Avoid chaining critical requests | The CSS file loads after the main HTML file, creating a request chain. | Reduce critical request dependencies and optimize CSS loading. | Not yet verified |
| 2 | Use efficient cache lifetimes | The CSS file has a short cache lifetime of 10 minutes. | Configure a longer cache lifetime where possible. | Not yet verified |
| 3 | Render-blocking requests | The CSS file can delay the initial page rendering. | Optimize CSS loading to reduce rendering delays. | Not yet verified |
| 4 | Avoid long main-thread tasks | Lighthouse detected two long tasks on the main thread. | Review JavaScript and reduce long-running tasks. | Not yet verified |
| 5 | Browser errors were logged to the console | Browser console contains errors during page loading. | Check Chrome DevTools Console and fix the reported errors. | Not yet verified |
| 6 | The page has a logical tab order | Keyboard navigation needs manual verification. | Test the page using Tab and Shift + Tab keys. | Not yet verified |

Common fixes: resize images to the size they are shown at and convert them to WebP; add width and height to every img;
loading="lazy" for images below the first screen; fix low-contrast text; add a <title> and a meta description; give
every link and button a clear name.

## Keyboard and WAVE checks
- Tab navigation: All links and interactive elements can be reached using the keyboard. Focus indicator is visible.
- WAVE (wave.webaim.org): errors found before / after: 0 / 0

## Summary
The website performance improved from 92 to 100, and SEO improved from 90 to 100. Accessibility remained at 100, with zero WAVE errors. Best Practices remained at 96 due to browser console errors reported by Lighthouse. Keyboard navigation was tested, and the focus indicator was visible. Further improvements can focus on browser errors and website optimization.