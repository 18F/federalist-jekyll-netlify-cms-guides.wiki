There are two main GitHub actions included with the ChildCare.gov site. The first is a broken link scanner, which is a NodeJS script that attempts to find any broken links that might exist on the State Resource pages on ChildCare.gov. The second is Pa11y, an accessibility scanner.

## Broken link scanner

One of the pain points of managing content on ChildCare.gov is that each state resource page contains dozens of external links which adds up fast since there are four pages each for all 56 states and territories. These external links often break for a myriad of reasons which leaves ChildCare.gov with a resource that is no longer useful for families. These broken links can persist for some time because finding them is often a reactionary exercise rather than a proactive one.

### GitHub action: NodeJS script

The broken link scanner is a NodeJS script that was created to help shift this process from reactive to proactive and reduce the amount of time that broken links exist on ChildCare.gov. The scanner lives in `scripts/scan-links.js` and is set up as a GitHub action that can be run on demand within the GitHub UI. The configuration file for it lives in `.github/workflows/main.yml`. You can see the version of Node used by looking for `node-version` in that file. At the time of writing this document, that was `14.x`.

![Broken links scan](https://raw.githubusercontent.com/18F/federalist-jekyll-netlify-cms-guides/main/images/image105.png)

_Broken links scan_

The screenshot above shows the process of clicks to trigger a run of the script. The script takes a few hours to complete per language because it’s currently written in a completely synchronous fashion. Behind the scenes, the script is looking at what directories to scan (currently `en/state-resources`) via the `[directoriesToScan](https://github.com/HHS/childcare-gov/blob/main/scripts/scan-links.js#L9)` property within the `config` and then scanning those directories to find all the Markdown files for each state and compile all of the URLs into a giant array which it then synchronously loops on, initiating an HTTP GET request to each URL and reading the response before continuing on to the next URL in the list.

As the script finds links which don’t return an HTTP 200 response, it outputs them to the console which you can view by clicking into the workflow once it’s complete. See the section on [false positives](https://github.com/HHS/childcare-gov/wiki/12-Broken-link-scanner-and-accessibility-scanner#false-positives). The synchronous nature of the script is the reason for its lengthy runtime; this could be improved by introducing some asynchronous code so that multiple requests can be fired at once since the requests and responses are not reliant on each other.

To set this up on a schedule, [follow the GitHub provided docs](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule). It’s recommended that you choose a time that is not right on the hour and since the runtime is long, avoid scheduling it to run too frequently; weekly is probably OK.

### Local execution

To run the broken link scanner locally:
* Make sure you have the following on your machine:
* A copy of the codebase, if not: `git clone https://github.com/HHS/childcare-gov && cd childcare-gov`
* NodeJS and NPM installed and on the system path, they should respond to:
* `node -v`
* `npm -v`
* Change directory into the scripts folder:
* `cd scripts/`
* To begin the scan:
* `node scan-links.js`

### False positives

Despite masking the scanner as a browser via its user-agent, the broken link scanner does encounter some false positives on sites using [https://support.cloudflare.com/hc/en-us/articles/200170076-Understanding-Cloudflare-Under-Attack-mode-advanced-DDOS-protection-](cloudflare DDoS protection) and occasionally a request will timeout resulting in a false positive.

## Pa11y

Pa11y is an automated accessibility (a11y) scanner that will scan any URL listed in its configuration file, `.pa11yci`, and provide a report of any accessibility issues that were found. It’s currently configured to run on every pull request that is created on the `HHS/childcare-gov` repository. Please see the [Pa11y configuration documentation](https://github.com/pa11y/pa11y-ci#configuration)
