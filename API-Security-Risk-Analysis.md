# API Security Risk Analysis - JSONPlaceholder REST API

**Future Interns Cybersecurity Internship | Task 3**

**Analyst:** Mubeen Waheed

**Date:** April 2026

**Assessment Type:** Read-Only API Security Risk Analysis

## Overview
This project documents a read-only API Security RIsk Analysis conducetd against the JSONPlaceholder public demo API (https://jsonplaceholder.typicode.com).
The goal was to think like a security consultant - identifying real-world API risks, classifying their severity, and suggesting remediation steps, without exploiting or attacking any system,

## Target API
| Field | Details |
|------|---------|
| API Namw | JSONPlaceholder |
| Base URL | https://jsnplaceholder.typicode.com |
| Tyoe | Public demo REST API |
| Auth Required | None (by designs) |

## Tools Used
| Tool | Purpose |
|-----|-------|
| Postman | API request testing, response inspection |
| Browser DevTools | Header and network analysis |

## Methodology 
Testing followed a 5-phase approach:
1. **Surface Mapping**: Identified all testable endpoints via documentation
2. **Authentication Testing**: Sent all requests without crendentials
3. **Authorization Testing**: IDOR chekcs via ID enumeration
4. **Write Operation Testing**: POST and DELETE without auth tokens
5. **Header Inspectiion**: Checked for missing security response headers

## Findings Summary 
|   | Finding | Severity | OWASP Category |
|-----|-----|----|----|
| 1 | Excessive Data Exposure on /users | High | API3:2023 |
| 2 | IDOR - User Profile Enumeration | High | API1:2023 |
| 3 | No Authentication on POST Operations | High | API2:2023 |
| 4 | No Authentication on DELETE Operations | High | API2:2023 |
| 5 | Missing Security Response Headers | Medium | API7:2023 |

## Ethical Disclaimer
All testing was conducted ethically and legally against a publicly available demo API explicitly designed for testing purposes. No exploitation, denial of service, or attacks against private or production systens were performed. This project is produced for educational and portfolio purposes as part of the Future Interns Cybersecurity Programme.

## Connect 
- Github: https://github.com/WaheedX-code
- LinkedIn: https://www.linkedin.com/in/mubeen-waheed-598239258
