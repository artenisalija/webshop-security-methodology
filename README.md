# Online Shop Security Assessment: Methodology

**Type:** Manual web application assessment under an authorized bug bounty program
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/artenisalija)

> This write-up covers **methodology only**. The program does not allow disclosure, so the company is not named and no results, technical details or account information are included.

---

## Overview

Online shops hold names, addresses, order history and loyalty data, and often combine several systems behind one website. This is the approach I use to check that one customer cannot reach another customer's data or account.

---

## Ground Rules

- Read the program's scope and rules before sending any request
- Researcher-owned accounts only, never other customers' data or identifiers
- No automated scanners, brute force or denial of service
- No bypassing of bot protection; those steps are done by hand in a normal browser
- No orders, and no forms that create work for staff

---

## Methodology

1. **Scope guard.** Send requests through a small wrapper that refuses any host outside the scope and keeps the request rate low.
2. **Application mapping.** Use the shop as a customer would, and read the client-side code to learn which systems and requests are involved.
3. **Two-account testing.** Create two accounts and check whether one can view or change the other's data.
4. **Session trust.** Check which part of a session proves identity, and that values a user can edit are not trusted.
5. **Account recovery and email changes.** Check that codes and links work only for the account and address they were issued for.
6. **Guest and customer separation.** Compare what a visitor and a signed-in customer can each do.
7. **Input handling.** Use harmless markers to see whether input is displayed safely.
8. **Links and redirects.** Check that addresses supplied by the browser cannot send users somewhere unexpected.

---

## Making Results Reliable

- **Control first.** Confirm that an action works for its rightful owner before testing it from another account.
- **Compare content, not just status codes.** Check whose data came back and whether anything changed.
- **Verify identifiers before use.** Systems can number the same customer differently, so confirm that an ID belongs to a test account before sending it.
- **Stop on surprises.** Scripts exit when a value is not the expected one.
- **Separate proof from assumption.** A generic error is not proof that a control works.
- **Clean up.** Restore test data and re-check the account after each test.

---

## Reporting

Every test is logged privately, including negative results. Only issues reproduced from start to finish are reported, and only through the program's platform.

A short assessment cannot prove that a platform has no vulnerabilities.

---

*Only test systems you own or have explicit permission to test.*
