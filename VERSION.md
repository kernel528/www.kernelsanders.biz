# Used to track versions/releases.
* 0.1.1 - Initial commit.
* 0.1.2 - Initial .drone.yml.
* 0.2.1 - Updated .drone.yml with customizations.
* 1.0.0 - Tagged new release for www.kernelsanders.biz
* 1.0.3 - Refactored .drone.yml to use updated plugins.  Added updated slack notifications sectioned.
* 1.1.0 - Updated index.html and style.css based on ChatGPT feedback.
* 1.1.1 - Updated index.html with updated version.
* 1.1.2 - Updated badge links in README.md
* 1.1.3 - Updated to base image kernel528/alpine:3.21.2
* 1.1.4 - Updated to use kernel528/httpd:2.4.63, which uses base image kernel528/alpine:3.21.3.
* 1.1.5 - Updated to use kernel528/httpd:2.4.63-3.22, which uses base image kernel528/alpine:3.22.0.
* 1.1.6 - Updated to use kernel528/httpd:2.4.64-3.22.1, which uses base image kernel528/alpine:3.22.1
* 1.1.7 - Updated to use kernel528/httpd:2.4.65, which uses base image kernel528/alpine:3.22.1.09.
* 1.1.8 - Updated to use kernel528/httpd:2.4.65, with updated based image kernel528/alpine:3.22.2.
* 1.1.9 - Updated to use kernel528/httpd:2.4.66, with updated based image kernel528/alpine:3.23.2.
* 1.2.0 - Added linting, link checks, and smoke tests in Drone CI.
* 2.0.0 - Redesign of site using codex, updating with horizontal scrolling for linux sites and nicer design layout.
* 2.0.2 - Added cache-busting for style.css and bumped site version.
* 2.0.3 - Bumped site version for cache-busted assets.
* 2.0.4 - Updated hero and footer link order and tightened button layout.
* 2.0.5 - Darkened background gradient and removed glow accents.
* 2.0.6 - Updated base image to kernel528/httpd:2.4.66-3.23.3 and refreshed documentation.
* 2.1.0 - Updated base image to kernel528/httpd:2.4.68-3.24.1.
* 2.1.1 - Release created after Drone smoke-test version logging and YAML fixes.
* 2.2.0 - Updated to kernel528/httpd:2.4.68-3.24.1_1, refreshed npm security dependencies, and isolated Drone smoke tests.
* 2.2.1 - Applied several dependabot security patches and local tweaks.
* 2.2.2 - Applied several bump follow-redirects from 1.16.0 to 1.16.1. Other minor patches.
* 2.2.3 - Updated base image to 3.24.3_1 and httpd to v2.4.69.
* 2.2.4 - Fixed issue with incorrect site version info.
* 2.3.0 - Updated HTTPD/Alpine base image for the current CA trust store and security fixes; upgraded CI Node.js and npm security dependencies.
* 2.3.1 - Updated base image to kernel528/httpd:2.4.69-3.24.3_3 after the Alpine 3.24.3_3 release.
* 2.3.2 - Updated base image to kernel528/httpd:2.4.69-3.24.4_1 (Alpine 3.24.4); upgraded Stylelint to 18 and stylelint-config-standard to 41 from Dependabot PRs #107 and #106.
* 2.3.3 - Updated base image to kernel528/httpd:2.4.69-3.25.1_1 (Alpine 3.25.1).
* 2.3.4 - Updated base image to kernel528/httpd:2.4.72-3.25.1_1 for HTTPD security fixes.
