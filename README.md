# Mawethu Gym Access – Manual Testing

Practical Project 1: Manual Testing
Course reference: Macquarie University – Software Quality Assurance and Testing

This repository holds the manual QA deliverables for the **Mawethu Gym Access** web application: test plan, test cases, execution records, defect log and screenshot evidence.

| | |
|---|---|
| **Application under test** | Mawethu Gym Access – `http://localhost:5265` |
| **Test execution date** | 01 December 2026 |
| **Environment** | Microsoft Edge on Windows desktop, local development server (port 5265) |
| **Tester** | _[Add your name]_ |
| **Result** | 16 test cases executed, 16 passed, 0 failed, 5 defects / observations logged |

## Repository structure

```
mawethu-gym-manual-testing/
├── README.md        ← this file (all deliverables)
├── docs/            ← Word version of the deliverables
└── screenshots/     ← evidence images FIG-01 to FIG-14
```

## Contents

1. [Test plan](#1-test-plan)
2. [Test cases](#2-test-cases)
3. [Test execution records](#3-test-execution-records)
4. [Defect and observation log](#4-defect-and-observation-log)
5. [Visual test evidence](#5-visual-test-evidence)

---

## 1. Test plan

### 1.1 Objective

Manually test the Mawethu Gym Access web application to verify functional accuracy, input validation, error handling and UI consistency across authentication (`/login`), role-based routing (`/overview` for Admin, `/dashboard` for Front Desk staff), staff and member registration, biometric face enrollment (`/scan`) and public navigation (`/`).

### 1.2 Scope

**In scope – functional**
- Sign-in and the "Signing in..." loading state on `/login`.
- Role-based redirection to the Admin Dashboard (`/overview`) and Staff Overview (`/dashboard`).
- Creating a staff account and registering a gym member (e.g. M010).
- Biometric face-enrollment consent, camera activation and enrollment flow on `/scan?mode=enroll&memberId=5`.
- Public landing page navigation (`/`).

**In scope – negative and validation**
- Blank required fields on the login, staff creation and member registration forms.
- Invalid credentials and long / unregistered username input.
- Password minimum-length enforcement (8 characters entered against a 12-character rule).

**In scope – UI / UX and security (non-functional)**
- Password masking and the show / hide toggle.
- Generic authentication error messaging that avoids user enumeration.
- Visual consistency of navigation, brand lockups, camera readiness indicators and viewport framing.

**Out of scope**
- Automated performance / load testing, backend database profiling, and production TLS / HTTPS provisioning on the local dev server.

### 1.3 Test approach

All testing is manual and black-box, run through the browser against the local build.

- **Positive testing** – valid flows work as intended (TC-01, 08, 13, 15, 16).
- **Negative testing** – blank, invalid and oversized inputs are rejected with correct messaging (TC-04 to 07, 09 to 11, 14).
- **Boundary value analysis** – 12-character password minimum tested with 8 characters (TC-12); very long username (TC-07).
- **UI / usability inspection** – masking, toggle behaviour, layout, spacing and branding (TC-02, 03, 16, DEF-01 to 05).
- **Functional vs non-functional** – authentication, forms and enrollment are functional checks; usability, visual consistency and security messaging are non-functional checks.

### 1.4 Test environment and prerequisites

- Application URL: `http://localhost:5265` (local development server).
- Browser / OS: Microsoft Edge on a Windows desktop viewport.
- Accounts: `demo.admin` (Demo Administrator) and `demo.staff` (Demo Front Desk).
- Sample data: members Esethu Taba and Sibusiso Makaula (M010); staff entry Mbali Mgidi.
- A working webcam for the face-enrollment tests.

### 1.5 Entry and exit criteria

- **Entry:** the local server runs on `localhost:5265`, pages load without HTTP 404 / 500 errors, and test cases are defined.
- **Exit:** all planned test cases are executed, actual results and statuses are recorded, defects and observations are logged, and screenshot evidence is mapped to each test case.

### 1.6 Defect severity scale

| Severity | Meaning |
|---|---|
| Medium | Feature works but a visible part of its behaviour or feedback is wrong or unclear; fix before release. |
| Low | Cosmetic or minor usability issue with no effect on completing the task. |
| Info / Low | Observation for the product owner; no functional impact. |

---

## 2. Test cases

| TC ID | Module / Area | Category | Scenario and steps | Test data | Expected result |
|---|---|---|---|---|---|
| TC-01 | Login (`/login`) | Positive | **Valid staff sign-in.**<br>1. Open `http://localhost:5265/login`.<br>2. Enter valid username and password.<br>3. Submit the form. | Valid staff credentials (`demo.staff`) | Form shows "Signing in..." and authenticates the user into the workspace. |
| TC-02 | Login (`/login`) | UI / UX | **Password masked by default.**<br>1. Navigate to `/login`.<br>2. Enter characters in Password. | Demo staff password | Characters are masked and the visibility (eye) icon is shown. |
| TC-03 | Login (`/login`) | UI / UX | **Password visibility toggle.**<br>1. Enter the password on `/login`.<br>2. Click the eye icon. | Demo staff password | Characters become visible as plain text and the icon state updates. |
| TC-04 | Login (`/login`) | Negative | **Valid username, invalid password.**<br>1. Enter `demo.staff`.<br>2. Enter a wrong password and submit. | `demo.staff` / wrong password | Login rejected; generic message "Invalid username or password." shown. |
| TC-05 | Login (`/login`) | Negative | **Blank username.**<br>1. Leave "Username, member number or email" empty.<br>2. Attempt to submit. | Blank username | "Please fill out this field." blocks submission. |
| TC-06 | Login (`/login`) | Negative | **Blank password.**<br>1. Enter `demo.admin`.<br>2. Leave Password blank and submit. | `demo.admin` / blank | "Please fill out this field." prompts for a password. |
| TC-07 | Login (`/login`) | Boundary / Negative | **Long / unregistered username.**<br>1. Enter a very long random string as username.<br>2. Submit. | Long string (`ajajuajsu…`) | No HTTP 500; "Invalid username or password." displayed. |
| TC-08 | Admin Dashboard (`/overview`) | Positive | **Dashboard load and KPIs.**<br>1. Sign in as Admin.<br>2. View `/overview`. | Admin session (Demo Administrator) | "Good to see you, Demo." with member, staff, payment and revenue / plan summaries. |
| TC-09 | Staff Account (`/overview#member-audit`) | Negative | **Required Username.**<br>1. Open "Create a staff account".<br>2. Enter Full name and Role (Front desk).<br>3. Leave Username blank and submit. | Mbali Mgidi; Username blank; Front desk | "Please fill out this field." on Username. |
| TC-10 | Staff Account (`/overview#member-audit`) | Negative | **Required Recovery email.**<br>1. Fill Full name and Username.<br>2. Leave Recovery email blank and submit. | `mbaliMgid`; email blank | "Please fill out this field." on Recovery email. |
| TC-11 | Staff Account (`/overview#member-audit`) | Negative | **Required Initial password.**<br>1. Fill Full name, Username, Recovery email, Role (Staff).<br>2. Leave Initial password blank and submit. | `mbasa.mgidi@capaciti.org.za`; password blank | "Please fill out this field." on Initial password. |
| TC-12 | Staff Account (`/overview#member-audit`) | Boundary / Validation | **12-character password minimum.**<br>1. Enter an 8-character password.<br>2. Click Create account. | 8-character password | Browser asks the user to lengthen the text to 12 characters or more. |
| TC-13 | Staff Portal (`/dashboard`) | Positive | **Staff Overview and check-in confirmation.**<br>1. Open `/dashboard` as Front Desk.<br>2. Check member status and check-in alert. | Staff session (Demo Front Desk) | Staff Overview, "Esethu Taba checked in." and counters (4 members, 4 active, 4 check-ins). |
| TC-14 | Member Registration (`/dashboard`) | Negative | **Required Email address.**<br>1. Enter Full name, Member number, Phone, plan (1 Month).<br>2. Leave Email blank and submit. | Sibusiso Makaula; M010; 0617892214; email blank | "Please fill out this field." on Email address. |
| TC-15 | Face Check-in (`/scan?mode=enroll&memberId=5`) | Positive / Functional | **Face-enrollment consent and camera start.**<br>1. Open the enroll URL.<br>2. Review the privacy notice and tick consent.<br>3. Click Start Face Enrollment and select the member. | Consent ticked; M010 — Sibusiso Makaula | Clear privacy notice; camera activates with Capture Face / Stop Camera; member selected. |
| TC-16 | Public Home (`/`) | Positive / Navigation | **Landing page rendering.**<br>1. Navigate to `http://localhost:5265`.<br>2. Inspect header links, hero and Log in button. | Public route | Landing page loads with MAWETHU GYM branding, navigation (About, Membership, Location, Log in) and hero content. |

---

## 3. Test execution records

Executed on 01 December 2026 in Microsoft Edge against `http://localhost:5265`.

| TC ID | Test summary | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|---|
| TC-01 | Valid sign-in loading state | "Signing in..." and authenticates | Button showed "Signing in..." during the request. | ✅ Pass | Screenshot (138) – _not included_ |
| TC-02 | Default password masking | Masked with toggle icon | Dots shown with eye icon visible. | ✅ Pass | Screenshot (138) – _not included_ |
| TC-03 | Password visibility toggle | Eye icon reveals password | Toggle displayed the password in plain text. | ✅ Pass | Screenshot (139) – _not included_ |
| TC-04 | Invalid credentials error | Generic error banner | "Invalid username or password." shown without exposing field details. | ✅ Pass | Screenshot (140) – _not included_ |
| TC-05 | Blank username validation | Prompt on username | Browser prompted "Please fill out this field." | ✅ Pass | [FIG-01](#fig-01) |
| TC-06 | Blank password validation | Prompt on password | With `demo.admin` entered, blank password triggered the prompt. | ✅ Pass | [FIG-02](#fig-02) |
| TC-07 | Long username handling | No HTTP 500; generic error | Displayed "Invalid username or password." with no crash. | ✅ Pass | [FIG-03](#fig-03) |
| TC-08 | Admin Dashboard view | "Good to see you, Demo." and KPIs | `/overview` loaded: Total members 4, Active members 4, Staff accounts 3, Payments collected R 560. | ✅ Pass | [FIG-04](#fig-04) |
| TC-09 | Staff form – blank username | Prompt on Username | Blank Username showed the prompt. | ✅ Pass | [FIG-05](#fig-05) |
| TC-10 | Staff form – blank email | Prompt on Recovery email | Blank Recovery email showed the prompt. | ✅ Pass | [FIG-06](#fig-06) |
| TC-11 | Staff form – blank password | Prompt on Initial password | Blank password showed the prompt. | ✅ Pass | [FIG-07](#fig-07) |
| TC-12 | Staff form – 8-char password | Requires 12+ characters | Prompt: "Please lengthen this text to 12 characters or more (you are currently using 8 characters)." | ✅ Pass | [FIG-08](#fig-08) |
| TC-13 | Staff Overview and check-in | Overview, check-in alert, stats | `/dashboard` showed "Esethu Taba checked in." and 4 / 4 / 4 counters. | ✅ Pass | [FIG-09](#fig-09) |
| TC-14 | Member form – blank email | Prompt on Email address | Blank email showed the prompt. | ✅ Pass | [FIG-10](#fig-10) |
| TC-15 | Face enrollment flow | Consent, camera start, member select | Consent ticked, camera started, M010 — Sibusiso Makaula selected. | ✅ Pass | [FIG-11](#fig-11), [FIG-12](#fig-12), [FIG-13](#fig-13) |
| TC-16 | Public landing page | Renders landing page and Log in CTA | Loaded with MAWETHU GYM, nav links and hero section. | ✅ Pass | [FIG-14](#fig-14) |

| Test cases planned | Executed | Passed | Failed |
|:-:|:-:|:-:|:-:|
| 16 | 16 | 16 | 0 |

---

## 4. Defect and observation log

| ID | Related TC | Summary and steps | Expected vs actual | Severity | Status | Evidence |
|---|---|---|---|---|---|---|
| DEF-01 | TC-03 | **Password stays unmasked while "Signing in..." is active.**<br>1. Open `/login`.<br>2. Click the eye icon.<br>3. Submit. | **Expected:** re-mask or protect the password during submission.<br>**Actual:** plain-text password remains visible. | Low | Open | Screenshot (139) – _not included_ |
| DEF-02 | TC-15 | **Biometric readiness indicators stay unlit with a face in frame.**<br>1. Open `/scan?mode=enroll&memberId=5`.<br>2. Start the camera and position the face in the frame. | **Expected:** One face, Position, Lighting and Image quality indicators update.<br>**Actual:** indicators appear inactive and status text is cut off. _Note: the face fills the guide frame; retest at a normal distance with a full-window capture to rule out positioning._ | Medium | Open | [FIG-13](#fig-13) |
| DEF-03 | TC-13, TC-15 | **Sidebar brand reads "GYMACCESS".**<br>1. Open `/dashboard` or `/scan`.<br>2. Inspect the sidebar brand title. | **Expected:** clear spacing between MAWETHU, GYM and ACCESS.<br>**Actual:** GYM and ACCESS appear fused. | Low | Open | [FIG-09](#fig-09), [FIG-11](#fig-11), [FIG-13](#fig-13) |
| DEF-04 | TC-16 | **Hero CTA buttons clipped on the landing page.**<br>1. Open `http://localhost:5265` at standard desktop height.<br>2. Inspect below the hero copy. | **Expected:** CTAs fit the initial viewport.<br>**Actual:** buttons are partially cut off at the lower edge. | Low | Open | [FIG-14](#fig-14) |
| DEF-05 | TC-16 | **"MAGNIFICENT GYM" lettering behind MAWETHU GYM branding.**<br>1. Open `http://localhost:5265`.<br>2. Inspect the hero image. | **Expected:** imagery matches the MAWETHU GYM brand.<br>**Actual:** "MAGNIFICENT GYM" appears in the hero photo. | Info / Low | Open | [FIG-14](#fig-14) |

**Severity count:** Medium 1 (DEF-02) · Low 3 (DEF-01, 03, 04) · Info / Low 1 (DEF-05)

### Evidence notes to verify

- **TC-07:** the password field in FIG-03 looks empty while the error banner shows. An empty password is blocked by client-side validation (TC-06), so confirm what was typed and record it as the test data.
- **TC-08:** Payments collected (R 560) and Staff accounts (3) are visible in FIG-04; the Monthly revenue and Membership plans panels sit below the fold and are not captured.
- **TC-01 to TC-04 and DEF-01:** Screenshots (138), (139) and (140) are not in this repo yet. Add them to `screenshots/` and link them here.

---

## 5. Visual test evidence

Screenshots captured on `http://localhost:5265` on 01 December 2026. The original capture file numbers are shown in brackets.

### Login and validation

<a id="fig-01"></a>
**FIG-01 (TC-05)** – Blank username validation (Screenshot 141)

![FIG-01](screenshots/FIG-01_TC-05_blank-username.jpg)

<a id="fig-02"></a>
**FIG-02 (TC-06)** – Blank password validation with `demo.admin` (Screenshot 142)

![FIG-02](screenshots/FIG-02_TC-06_blank-password.jpg)

<a id="fig-03"></a>
**FIG-03 (TC-07)** – Long username handled without HTTP 500 (Screenshot 143)

![FIG-03](screenshots/FIG-03_TC-07_long-username.jpg)

### Admin dashboard and staff account creation

<a id="fig-04"></a>
**FIG-04 (TC-08)** – Admin Dashboard KPIs (Screenshot 144)

![FIG-04](screenshots/FIG-04_TC-08_admin-dashboard.png)

<a id="fig-05"></a>
**FIG-05 (TC-09)** – Blank Username validation (Screenshot 145)

![FIG-05](screenshots/FIG-05_TC-09_staff-blank-username.png)

<a id="fig-06"></a>
**FIG-06 (TC-10)** – Blank Recovery email validation (Screenshot 146)

![FIG-06](screenshots/FIG-06_TC-10_staff-blank-email.png)

<a id="fig-07"></a>
**FIG-07 (TC-11)** – Blank Initial password validation (Screenshot 147)

![FIG-07](screenshots/FIG-07_TC-11_staff-blank-password.png)

<a id="fig-08"></a>
**FIG-08 (TC-12)** – 12-character minimum prompt with 8 characters entered (Screenshot 148)

![FIG-08](screenshots/FIG-08_TC-12_staff-short-password.png)

### Staff portal and member registration

<a id="fig-09"></a>
**FIG-09 (TC-13 / DEF-03)** – Staff Overview and check-in confirmation (Screenshot 149)

![FIG-09](screenshots/FIG-09_TC-13_staff-overview.jpg)

<a id="fig-10"></a>
**FIG-10 (TC-14)** – Register a member, blank Email address (Screenshot 150)

![FIG-10](screenshots/FIG-10_TC-14_member-blank-email.jpg)

### Biometric face enrollment

<a id="fig-11"></a>
**FIG-11 (TC-15 / DEF-03)** – Consent notice and initial state (Screenshot 153)

![FIG-11](screenshots/FIG-11_TC-15_enroll-consent.png)

<a id="fig-12"></a>
**FIG-12 (TC-15)** – Active camera with Capture Face and Stop Camera (Screenshot 154)

![FIG-12](screenshots/FIG-12_TC-15_enroll-camera.jpg)

<a id="fig-13"></a>
**FIG-13 (TC-15 / DEF-02 / DEF-03)** – M010 selected, face in frame, readiness pills unlit (Screenshot 155)

![FIG-13](screenshots/FIG-13_TC-15_enroll-member-selected.jpg)

### Public landing page

<a id="fig-14"></a>
**FIG-14 (TC-16 / DEF-04 / DEF-05)** – Public landing page (Screenshot 156)

![FIG-14](screenshots/FIG-14_TC-16_landing-page.jpg)

---

## Notes

- FIG-12 and FIG-13 show the tester's face. Crop or blur them if this repository is public.
- Demo passwords are deliberately left out of this README.
