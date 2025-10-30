# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static single-page HTML website for the "Keep Custer County Affordable Campaign" opposing Ballot 1A. The entire site is contained in a single self-contained HTML file with embedded CSS.

## File Structure

- `index.html` - Main (and only) HTML file containing the complete website with embedded styles

## Development

This is a pure HTML/CSS project with no build process, dependencies, or tooling required.

**To view the site:**
- Open `index.html` directly in a web browser, or
- Serve it with any static file server (e.g., `python3 -m http.server 8000`)

**To edit:**
- Modify `index.html` directly
- No compilation or build step needed
- Refresh browser to see changes

## Architecture

The HTML file is structured as a long-form persuasive landing page with the following sections:

1. **Hero** - Main headline and call-to-action
2. **Core Argument** - Two problem statements comparing federal vs local economic threats
3. **Comparison Section** - Three-column grid showing federal ($2.4M), local ($1.5M), and gap comparison
4. **Paradox Section** - Explaining the logical inconsistency in opposing only local taxes
5. **Business Owner Section** - Three scenario cards showing revenue projections
6. **Data Visualization** - Bar chart comparing federal vs local impacts
7. **Call to Action** - Final persuasive section with action buttons
8. **Footer** - Contact information and data sources

**Styling approach:**
- All CSS is embedded in `<style>` tags in the `<head>`
- Uses CSS Grid for responsive layouts
- Mobile-responsive with `@media` queries at 768px breakpoint
- Color scheme: Dark blues (#2c3e50, #34495e), red accents (#e74c3c), blue highlights (#3498db)

## Key Contact Information

- Website: http://kcca.info/
- Email: hello@kcca.info
