# Mediroza Hospital Penetration Testing Report

**Assignment:** WK4 Mediroza v1 — Batch B083  
**Target:** `https://medirozahospital.com`

## Summary

This report documents reconnaissance and the authorized patient-portal assessment, including an authentication bypass consistent with SQL injection. The test input `admin'--` was accepted with an incorrect password, allowing access to the portal.

After access was obtained, three assigned laboratory-report PDF files were downloaded. Password hashes were extracted from the PDFs and tested against a wordlist. The first two passwords were recovered using the initial wordlist; the third required an expanded wordlist.

## Reconnaissance

- WhatWeb reported HTTP `403 Forbidden` and identified LiteSpeed.
- The WHOIS lookup timed out or was interrupted.
- DNSRecon failed locally because of a Python `httpcore` import error, before DNS enumeration ran.
- `robots.txt` returned HTTP 200 and listed `/patient/`, `/staff/`, and `/old/`, as well as a sitemap URL.

## Main Findings

1. **Patient-portal SQL injection:** The login accepted `admin'--` with an incorrect password. This indicates that user input may alter the authentication SQL query.
2. **PDF report access:** Three assigned PDF files were downloaded after portal access was obtained.
3. **PDF password recovery:** Hashes were extracted; two passwords were recovered with the initial wordlist, and the third after expanding it.
4. **Path disclosure:** `robots.txt` disclosed application paths. This is reconnaissance information and does not by itself prove a vulnerability.

## Recommendations

Use parameterized SQL queries, enforce server-side password verification, apply per-record authorization to report downloads, protect sensitive files, and avoid relying on `robots.txt` to secure resources.

## Report and Evidence

The accompanying `Mediroza_Penetration_Test_Report.tex` contains the detailed methodology, findings, impact, remediation advice, and evidence checklist.

Before submission, verify all claims against the authorized test evidence, complete the report placeholders, and redact patient-identifying information, credentials, tokens, and recovered passwords.
