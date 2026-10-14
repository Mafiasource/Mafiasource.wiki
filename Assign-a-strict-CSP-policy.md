Dear users

A Content Security Policy (CSP) defines which front-end resources are allowed to be loaded and executed by your web application. These resources include scripts, stylesheets, fonts, images, and other asset types.

A traditional CSP configuration uses allowlists to specify which third-party domains are permitted for each resource type. If you require an even stricter security posture, consider researching nonce-based CSP implementations.

The default Mafiasource installation does not make it straightforward to configure a strict CSP in an HTTP(S) environment. However, the following CSP can serve as a starting point for securing your game in an HTTPS-only environment.

Replace [line 143](https://github.com/Mafiasource/Mafiasource/blob/c5b51faf83f5297467c86db71ec9db8c6712e7d6/public_html/.htaccess#L143) in [public_html/.htaccess](https://github.com/Mafiasource/Mafiasource/blob/c5b51faf83f5297467c86db71ec9db8c6712e7d6/public_html/.htaccess) with the snippet below. Be sure to replace all 6 `static.mafiasource.nl` instances with your own static asset domain.

```Header always set Content-Security-Policy "default-src 'self'; base-uri 'self'; object-src 'none'; frame-ancestors 'self'; form-action 'self'; img-src 'self' data: https:; style-src 'self' 'unsafe-inline' https://www.gstatic.com https://fonts.googleapis.com https://use.fontawesome.com https://static.mafiasource.nl; font-src 'self' https://fonts.gstatic.com https://use.fontawesome.com https://static.mafiasource.nl; script-src 'self' https://static.mafiasource.nl 'unsafe-inline' 'unsafe-eval' https://www.gstatic.com https://www.google.com https://www.paypalobjects.com https://challenges.cloudflare.com; worker-src 'self'; frame-src 'self' https://challenges.cloudflare.com; connect-src 'self' https://fonts.googleapis.com https://static.mafiasource.nl; upgrade-insecure-requests"```

**Note**: This policy is intended as a starting point and may require additional source directives depending on any third-party integrations or custom modifications used by your game.
