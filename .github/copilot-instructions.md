# Copilot Instructions for AI Overland

## Project Overview
This repository contains AI-powered vanlife and overland travel applications, consolidated into a single platform. The goal is to provide a comprehensive suite of tools for van dwellers and overland adventurers.

## Key Features & Domains
- **Trip Planning**: Route planning, waypoints, and itinerary management for off-road and overland travel
- **AI Integration**: AI-assisted recommendations for campsites, routes, gear, and weather
- **Vanlife Utilities**: Vehicle maintenance tracking, fuel/water/power monitoring, and supply checklists
- **Community**: Sharing routes, tips, and campsite reviews with other travelers

## Code Conventions
- Write clean, readable code with descriptive variable and function names
- Prefer modular, reusable components and functions
- Include comments for complex logic, especially around AI integration and mapping features
- Handle edge cases for offline/low-connectivity scenarios common in overland travel

## Technology Stack
- Document the stack in the README as it is established
- Prefer lightweight, mobile-friendly frameworks suitable for use on the road
- Use open-source mapping libraries (e.g., Leaflet, Mapbox) for map features
- Integrate with open data sources for trails, campsites, and points of interest (e.g., iOverlander, Campendium, USFS data)

## Testing
- Write unit tests for all AI recommendation logic and route calculations
- Test offline functionality and graceful degradation when APIs are unavailable
- Validate map and GPS features with mock coordinate data

## AI Features
- Be transparent about AI-generated content (label suggestions as AI-generated)
- Ensure AI recommendations are safe and relevant to overland/vanlife scenarios
- Implement fallback behavior when AI services are unavailable

## Pull Request Guidelines
- Describe what user-facing feature or fix the PR addresses
- Include screenshots or demo recordings for UI changes
- Ensure new dependencies are justified and lightweight
