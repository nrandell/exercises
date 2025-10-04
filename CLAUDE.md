# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static web application for displaying Armageddon VIIT (Very Intense Interval Training) exercises. The project consists of standalone HTML files with embedded CSS and JavaScript — no build system, dependencies, or external frameworks are used.

## Architecture

- **[index.html](index.html)**: Main exercise display page with comprehensive print functionality
  - Displays 45 exercises organized into 4 categories (Lower Body, Upper Body, Core, Full-Body)
  - Implements color-coded category system (green, blue, red, orange)
  - Features dual print modes: individual card printing and batch "Print All"
  - Print output generates landscape A4 cards with dual-orientation (upright and 180° rotated) for physical lamination

- **[exercises.html](exercises.html)**: Alternative/legacy version of the exercise display with simplified printing

## Key Features

### Print System
- Individual cards print in landscape A4 format with:
  - Large fonts (72pt titles, 22pt descriptions)
  - Color-coded borders matching exercise category
  - Dual orientation (content printed both right-side-up and upside-down on same page)
  - Designed for lamination and wall display
- "Print All" button generates complete deck for batch printing

### Category System
- Lower Body (green #27ae60): 12 exercises
- Upper Body (blue #3498db): 10 exercises
- Core & Stability (red #e74c3c): 13 exercises
- Full-Body Cardio & Power (orange #f39c12): 10 exercises

## Development

Since this is a static HTML project:
- Open HTML files directly in browser to view
- Use browser's "Open File" or local file server for testing
- No build, compile, or dependency installation steps required

## Testing Print Functionality

To test the print features:
1. Open [index.html](index.html) in browser
2. Click "Print Card" on any exercise to preview single-card printing
3. Click "Print All Cards" to preview batch printing
4. Use browser's print preview to verify A4 landscape formatting
