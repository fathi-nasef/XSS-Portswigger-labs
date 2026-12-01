## Reflected XSS into HTML context with nothing encoded
Reflected cross-site scripting (or XSS) arises when an application receives data in an HTTP request and includes that data within the immediate response in an unsafe way.

Suppose a website has a search function which receives the user-supplied search term in a URL parameter:

`https://insecure-website.com/search?term=gift`

The application echoes the supplied search term in the response to this URL:

`<p>You searched for: gift</p>`

Assuming the application doesn't perform any other processing of the data, an attacker can construct an attack like this:

`https://insecure-website.com/search?term=<script>/*+Bad+stuff+here...+*/</script>`

This URL results in the following response:

`<p>You searched for: <script>/* Bad stuff here... */</script></p>`

If another user of the application requests the attacker's URL, then the script supplied by the attacker will execute in the victim user's browser, in the context of their session with the application.

## Impact of reflected XSS attacks

If an attacker can control a script that is executed in the victim's browser, then they can typically fully compromise that user. Amongst other things, the attacker can:

- Perform any action within the application that the user can perform.
- View any information that the user is able to view.
- Modify any information that the user is able to modify.
- Initiate interactions with other application users, including malicious attacks, that will appear to originate from the initial victim user.

## How to find and test for reflected XSS vulnerabilities

**1. Test every entry point**  
Check every place the app accepts input separately: URL query parameters, body parameters, the URL file path, and HTTP headers (though header-based reflections may be harder to exploit in practice).

**2. Submit a random value**  
For each entry point, send a unique random alphanumeric string (~8 characters — short enough to pass most filters, long enough to avoid accidental matches). Check if it’s reflected in the response. Burp Intruder’s number payloads (random hex) plus grep payload settings can automate flagging which responses contain your value.

**3. Determine the reflection context**  
Wherever the value shows up in the response, identify exactly where: plain HTML text, inside a tag attribute (quoted or not), inside a JavaScript string, etc. This context determines what payload will actually work.

**4. Test a candidate payload**  
Based on that context, try an initial XSS payload designed to execute JavaScript if reflected unmodified. Easiest approach: send the request to Burp Repeater, keep the original random value in place next to your candidate payload, and set that random value as the search term in Repeater’s response view — Burp will highlight every reflection point for quick review.

**5. Try alternative payloads**  
If your payload gets modified or blocked, adjust based on the reflection context and whatever input validation/filtering is in place.

**6. Confirm in a real browser**  
Once a payload seems to work in Repeater, test it in an actual browser (paste the URL, or modify the request via Burp Proxy’s intercept). A simple payload like `alert(document.domain)` is ideal since it produces a visible popup confirming successful execution.

**Key takeaway:** Burp Suite’s scanner catches the vast majority of reflected XSS automatically — manual testing fills in the gaps for trickier contexts or custom filtering.
