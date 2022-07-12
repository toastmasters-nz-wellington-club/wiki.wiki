# The Club Wiki

## Overview

We are using GitHub Wiki.  
Static Site built with
 - [mkdocs](https://www.mkdocs.org/)
 - [material theme](https://squidfunk.github.io/mkdocs-material/) via GitHub Actions.  
 - [monorepo plugin for mkdocs](https://github.com/backstage/mkdocs-monorepo-plugin)

## Other considered options

We also considered using something like [wiki.js](https://js.wiki/) or [mediawiki](https://www.mediawiki.org/wiki/MediaWiki) deployed on a dedicated hosting. However, that would involve more maintenance for the infrastructure and, perhaps, more engineering effort.

Using GitHub does not require maintaining our own server, storage and backup infrastructure.
The static-publishing part (mkdocs) requires some engineering expertise, however in the worst case scenario that can be abandoned and the club can fall back to using only GitHub Wiki for both editing and reading. However, then Google Analytics will not be available.