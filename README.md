# Jenkins-Assignment3-55678

A static single-page website (Lumen Software Studio, fictional) deployed automatically by a local Jenkins pipeline.

## Prerequisites
- Windows 10/11 with Docker Desktop (Linux-container mode)
- Local Jenkins controller at http://localhost:8080 with the Pipeline and Git plugins
- Git available inside Jenkins
- A GitHub account and this repository

## Deployment method
1. Commit changes to `main`.
2. Jenkins checks out `main`, verifies `index.html` (non-empty, required marker present), and copies it to the shared deployment directory only if it changed.
3. Nginx serves the deployment directory read-only.

## Expected local URL
http://localhost:9090
