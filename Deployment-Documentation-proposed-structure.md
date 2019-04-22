Proposed organization for the Deployment documentation (https://govready-q.readthedocs.io/en/latest/Deploy.html). This is related to issue #581.

# Documentation Page Categories

(note: this is not written in the form of page titles, currently. most of the bulleted items are more of a description than a page title)

## About GovReady-Q
(Previously "What You Most Need to Know About GovReady-Q)

## Installation and Deployment
* Overview
* Docker, this is all-in-one. (keep this fairly complete, as it currently is, because having an easy-to-follow quickstart is valuable)
* Installing without Docker, OS-specific. (link to other pages for post-installation config, or optional software like DB, etc.)
  * Software Requirements (all OSes)
  * Ubuntu/Debian (apt-based)
  * RHEL/CentOS/Amazon Linux 2 (yum-based)
  * Mac
  * Windows (may end up being, roughly, "run Docker")
* Configuring Q to use a DB other than SQLite
  * PostgreSQL
  * MySQL/MariaDB
* Configuring a reverse proxy webserver
  * Apache
  * Nginx
* Production vs. Development setup
  * on Development page: add a link to the "Testing" section. currently, this is absent
* Environment Settings (existing page) 
* Applying Custom Organization Branding (existing page)

## Permissions

## Authoring Compliance Apps

## Automation API

## Data Design Guide

## Testing

# Additional issues to address

Software Requirements page should list in separate sections for software which is: mandatory-for-install (e.g., python3), mandatory-for-full-functionality (e.g., wkhtmltopdf), or optional depending-on-needs (e.g., mysql).

There is an inconsistency about whether any SMTP server can be used, or whether incoming mail (but not outgoing) requires Mailgun specifically.

Some information on the "Deploying with Docker" page, and in `introduction.html`, should be ported into other pages. These two pages are more comprehensive in some areas than other pages are. (e.g., Docker instructions are the only reference to test scripts inside the Deployment section, and `introduction.html` has a partial Software Requirements list).

Intra-doc links sometimes use absolute URIs (which works in the Github repo as .md files, but doesn't work when browsing local files), and sometimes use relative URIs (which works when browsing local files, but not in the Github repo). Ideally, one or the other would be chosen, and then used consistently.

References to `environment.json` in the install directions would benefit from a hyperlink to the Environment Settings page.