# YSC Website Update — Owner's Guide

## What changed

- `team.html` is now a searchable directory for the exact 47 names in the supplied Autumn–Winter 2026 roster, organized under the original 11 ministries. Spelling and leader designations were carried over from the supplied website.
- `apply.html` embeds the published Tally application at `https://tally.so/r/Qo0jAA`. Tally collects applications for three-month cohorts; applicants select an intake preference, provide limited contact/location details, describe realistic availability, rank three ministry preferences, list activities, and answer one personal statement plus one original creative prompt.
- All main-site Apply links now point to `apply.html` rather than the old Google Form.
- `letter-workflow.html` explains the internal review and official ministry delivery process. `letters.html` links to it.
- The existing `letter-october.html`, `letter-november.html`, `letter-december.html`, `letter-simple.html` and all existing PDFs were not edited.

## Application delivery activation

The application is embedded from `https://tally.so/r/Qo0jAA`. Tally stores responses in the form owner's workspace. In the Tally form settings, enable self email notifications and set the recipient to `mirkamamatkarimov@gmail.com`; restrict workspace access to authorised YSC admissions reviewers. Before applications open publicly:

1. Confirm the Tally notification recipient and workspace access.
2. Deploy the website and open `apply.html` to confirm the embedded form loads.
3. Submit one controlled test application and verify the notification and response in Tally.
4. Remove the test response according to the organisation's retention practice, and document who can access the application inbox and Tally workspace.

Applications may include information from minors. Review Tally's current privacy terms and data-retention settings before collecting real applications, and do not request passwords, government ID numbers, home addresses or family financial information.

## Application languages

The full-page embed leaves language selection to Tally. Set English as the default language, then open the form's `Settings` → `Translations` and add Russian and Uzbek. Tally multilingual forms require Tally Pro. Keep the embed URL free of an `_lang` parameter so Tally can detect a respondent's browser language and show its language picker.

Review all three versions in Tally Preview before opening applications. Check every question, description, answer option, validation message, confirmation screen and respondent email. Export each translation CSV, have a fluent reviewer check the wording, and import any corrections before publishing. Keep the three versions aligned whenever the application changes.

## Cohort options

The application currently offers: Next available cohort, Following cohort, and Flexible. Each is described as a three-month cohort. Once dates are approved, update the labels and intake notice in `apply.html`; do not display unconfirmed dates as official.

## Letter dispatch policy

Recommended owner sequence:

1. Ministry team authors the draft and source list.
2. Ministry team leader confirms the team's agreement and clarity.
3. Research & Policy Review Team verifies claims, dates, source quality, respectful tone and whether recommendations fit the ministry's remit.
4. Project manager or authorised lead approves the final PDF.
5. One authorised sender submits it from the YSC-controlled official inbox to an address verified on the ministry's official website or government directory.
6. Archive the exact version, recipient channel, sent date and acknowledgment; follow up once after about 10 working days if appropriate.

Use the copyable email template on `letter-workflow.html`. A sent status must only be assigned after delivery is confirmed; acknowledged and responded are separate statuses. Never invent ministry addresses or publish private officials' contact details.

## Recommended email identity

The site currently lists `mirkamamatkarimov@gmail.com`. Use it only if the project leadership controls the account and has agreed it is the authorised sender. A dedicated organisation-domain mailbox can be considered later after the domain and mailbox are configured. Do not use personal student accounts for official dispatch.


## Application page layout

The application is embedded from Tally on `apply.html`. Applicants complete and submit the form in Tally; set Tally self email notifications to `mirkamamatkarimov@gmail.com` and verify that setting before accepting applications.
