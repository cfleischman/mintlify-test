# Mintlify Navigation Not Rendering — Reproducer

## Problem

The sidebar navigation and dropdown selector do not render on the deployed site.
The top navbar (EHR Login, System Status, Contact Support) works correctly, and
individual article pages load their content. However, the navigation configuration
appears to be empty on the client side, causing the sidebar to collapse to 0x0 pixels.

## What's in this package

- docs.json — full site configuration (theme: maple, dropdowns navigation)
- .mintignore — ignore rules (negation patterns to whitelist specific .mdx files)
- index.mdx — landing page with CardGroup/Card components
- static/img/elation-logo.svg — logo
- articles/salesforce/**/*.mdx — the 37 article pages referenced in navigation and index

## What we've tried

1. Navigation patterns: groups, tabs, dropdowns — all result in empty navigation
2. File extensions: converted all articles from .md to .mdx, removed extensions from docs.json paths
3. .mintignore: aggressive ignore-then-whitelist to prevent non-navigation MDX files from crashing the build
4. MDX compatibility: fixed iframe attributes to JSX camelCase
5. Schema validation: docs.json passes validation against https://mintlify.com/docs.json

## What works

- Top navbar renders (links + CTA button)
- Footer renders
- Individual article pages serve content at their URLs

## What doesn't work

- Sidebar navigation is absent (0x0px in DOM)
- Dropdown selector does not appear

## Deployment details

- Theme: maple
- Branch: feature/mintlify-setup
- Site: elationhealth.mintlify.io (access code: cowboyconan)
- Repo: elationemr/help-center (GitHub)

## Questions

1. Is there a build log we can check for errors during navigation processing?
2. Could the .mintignore negation patterns (! after **/*.mdx) be failing silently?
3. Is there a known issue with maple theme + dropdowns containing groups?
4. Does the nested article path structure cause any issues?
