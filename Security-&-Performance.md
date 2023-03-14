## [Security](https://angular.io/guide/security)

There are 3 big topics about security in Angular applications:
* Vulnerabilities
* HTTP security headers
* [Sanitizer](https://angular.io/api/core/Sanitizer)

### Vulnerabilities

In addition to the abovementioned points we recommend:

* run [npm audit](https://docs.npmjs.com/cli/v8/commands/npm-audit) in your pipeline to be able to respond quickly to new security vulnerabilities 
* check your dependencies also for your released versions that are running in production regularly
* for advanced security scans there are also commercial tools that can be used (e.g. [Black Duck](https://www.blackducksoftware.com/))

### HTTP security headers

On overview about protecting your application could be found [here](https://www.invicti.com/blog/web-security/http-security-headers/). 

A check can be done for example via [snyk's Website Vulnerability Scanner](https://snyk.io/website-scanner/).

### [Sanitizer](https://angular.io/api/core/Sanitizer)

Sanitization is the inspection of an untrusted value, turning it into a value that is safe to insert into the DOM. More info can be found in the [Angular Docs](https://angular.io/guide/security#sanitization-and-security-contexts).

## Performance

A tool for analysing and optimizing your application is [lighthouse](https://developer.chrome.com/docs/lighthouse/overview/).
