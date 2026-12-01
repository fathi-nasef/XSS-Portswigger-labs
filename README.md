# PortSwigger XSS Labs — Write-ups

Solutions and notes for the Cross-Site Scripting (XSS) lab series from [PortSwigger's Web Security Academy](https://portswigger.net/web-security/cross-site-scripting), covering Reflected, Stored, and DOM-based XSS across every lab in the series, plus exploitation techniques (credential harvesting, CSRF chaining) and advanced filter/CSP bypasses.

**Author:** Fathy Nasef — Cybersecurity Engineer | Red Team | Junior Penetration Tester

---

## 🗂️ Lab Index (click a lab to open its folder)

### Reflected XSS

- [Reflected XSS into HTML context with nothing encoded](Reflected%20XSS%20into%20HTML%20context%20with%20nothing%20encoded)
- [Reflected XSS into a JavaScript string with angle brackets HTML encoded](Reflected%20XSS%20into%20a%20JavaScript%20string%20with%20angle%20brackets%20HTML%20encoded)
- [Reflected XSS into HTML context with most tags and attributes blocked](Reflected%20XSS%20into%20HTML%20context%20with%20most%20tags%20and%20attributes%20blocked)
- [Reflected XSS into HTML context with all tags blocked except custom ones](Reflected%20XSS%20into%20HTML%20context%20with%20all%20tags%20blocked%20except%20custom%20ones)
- [Reflected XSS with some SVG markup allowed](Reflected%20XSS%20with%20some%20SVG%20markup%20allowed)
- [Reflected XSS in Canonical Link Tag](Reflected%20XSS%20in%20Canonical%20Link%20Tag)
- [Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped](Reflected%20XSS%20into%20a%20JavaScript%20String%20with%20Single%20Quote%20and%20Backslash%20Escaped)
- [Reflected XSS into a Template Literal with Angle Brackets, Single, Double Quotes, Backslash and Backticks Unicode-Escaped](Reflected%20XSS%20into%20a%20Template%20Literal%20with%20Angle%20Brackets%2C%20Single%2C%20Double%20Quotes%2C%20Backslash%20and%20Backticks%20Unicode-Escaped)
- [Reflected XSS with AngularJS Sandbox Escape without Strings](Reflected%20XSS%20with%20AngularJS%20Sandbox%20Escape%20without%20Strings)
- [Reflected XSS with AngularJS Sandbox Escape and CSP](Reflected%20XSS%20with%20AngularJS%20Sandbox%20Escape%20and%20CSP)
- [Reflected XSS with Event Handlers and href Attributes Blocked](Reflected%20XSS%20with%20Event%20Handlers%20and%20href%20Attributes%20Blocked)
- [Reflected XSS in a JavaScript URL with Some Characters Blocked](Reflected%20XSS%20in%20a%20JavaScript%20URL%20with%20Some%20Characters%20Blocked)
### Stored XSS

- [Stored XSS](Stored%20XSS)
- [Stored XSS into anchor href attribute with double quotes HTML-encoded](Stored%20XSS%20into%20anchor%20href%20attribute%20with%20double%20quotes%20HTML-encoded)
- [stored XSS with emcode first angle brackets <>](stored%20XSS%20with%20emcode%20first%20angle%20brackets%20%3C%3E)
- [Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped](Stored%20XSS%20into%20onclick%20event%20with%20angle%20brackets%20and%20double%20quotes%20HTML-encoded%20and%20single%20quotes%20and%20backslash%20escaped)
### DOM-Based XSS

- [DOM-based XSS](DOM-based%20XSS)
- [DOM XSS in innerHTML sink using source location.search](DOM%20XSS%20in%20innerHTML%20sink%20using%20source%20location.search)
- [DOM XSS in jQuery anchor href attribute sink using location.search source](DOM%20XSS%20in%20jQuery%20anchor%20href%20attribute%20sink%20using%20location.search%20source)
- [DOM XSS in jQuery selector sink using a hashchange eventAPPRENTICE](DOM%20XSS%20in%20jQuery%20selector%20sink%20using%20a%20hashchange%20eventAPPRENTICE)
- [DOM XSS in jQuery selector sink using a hashchange eventAPPRENTICE with Angle Brackets HTML-Encoded](DOM%20XSS%20in%20jQuery%20selector%20sink%20using%20a%20hashchange%20eventAPPRENTICE%20with%20Angle%20Brackets%20HTML-Encoded)
- [DOM XSS in `document.write` sink using source `location.search` inside a select element](DOM%20XSS%20in%20%60document.write%60%20sink%20using%20source%20%60location.search%60%20inside%20a%20select%20element)
- [DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded](DOM%20XSS%20in%20AngularJS%20expression%20with%20angle%20brackets%20and%20double%20quotes%20HTML-encoded)
- [Reflected DOM XSS through `eval()`](Reflected%20DOM%20XSS%20through%20%60eval%28%29%60)
### Exploitation Techniques

- [Exploiting XSS to Capture Passwords](Exploiting%20XSS%20to%20Capture%20Passwords)
- [Exploiting XSS to Capture Passwords (Blind-Reflected XSS Credential Harvesting)](Exploiting%20XSS%20to%20Capture%20Passwords%20%28Blind-Reflected%20XSS%20Credential%20Harvesting%29)
- [steal cookie through csrf token](steal%20cookie%20through%20csrf%20token)
- [Exploiting Cross-Site Scripting to Perform CSRF](Exploiting%20Cross-Site%20Scripting%20to%20Perform%20CSRF)
### Foundational Notes

- [Cross-Site Scripting Contexts](Cross-Site%20Scripting%20Contexts)
---

## ⚠️ Disclaimer

All labs completed on PortSwigger's official Web Security Academy — a legal, sandboxed training platform. These write-ups document methodology for educational purposes only; do not apply these techniques against systems you don't own or have explicit authorization to test.

---

## 🔗 Related

See my [TryHackMe Write-ups](https://github.com/fathi-nasef/TryHackMe-Writeups) repo for broader Red Team / penetration testing practice covering web attacks, Linux/Windows privilege escalation, network attacks, and OSINT.
