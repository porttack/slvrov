---
layout: page
title: Privacy Policy
permalink: /privacy/
---
<!--
DRAFT NOTES, delete before publishing
- Written by Claude, 2026-12-13, from an audit of what this site loads and stores, and modeled on the policy at learn.porttack.com/privacy/. The FERPA and children's wording is copied from that policy, not reviewed by a lawyer; those are legal claims for you to confirm.
- What I found: no accounts, forms, cookies or analytics; the calendar page loads FullCalendar from cdn.jsdelivr.net; the Year view saves two display choices in the browser's local storage (keys rov-year-hidden and rov-year-rows); events come from a file in the repository, because USE_SHEET is false in assets/js/rov-common.js.
- Not checked: whether the program's Google Calendar and Google Sheet (outside this site) collect anything beyond what Google says; I only link to them. Whether the events or pictures ever name or show individual students. How GitHub or jsDelivr log requests.
- If you turn USE_SHEET on, add a form, analytics or an embedded video, this page has to change first.
-->

Effective date: December 13, 2026

## Short version

This site does not collect, store, or transmit any personal information from anyone who visits it. There are no accounts, no forms, no cookies, and no analytics or tracking scripts.

Two things are worth knowing. The Calendar page loads a calendar library from another site, jsDelivr. And the Year page remembers two display choices (which categories you have hidden, and how the months are laid out) in your own browser. Both are explained below.

## Why that is true, technically

This site is built with [Jekyll](https://jekyllrb.com/) and published through [GitHub Pages](https://pages.github.com/). At publish time every page is compiled once into a plain HTML file, and GitHub Pages serves those exact files to every visitor.

- **There is no server-side application and no database.** The events on the Calendar, Newsletter and Year pages come from a data file stored in the site's repository, not from a form, an account or a database. Your browser reads that file and draws the page.
- **There are no forms or submission handlers.** Nothing on this site asks a visitor to type in a name, an email address or anything else that is sent anywhere.
- **The entire site is public source.** Every file is in the public repository at [github.com/porttack/slvrov](https://github.com/porttack/slvrov). Anyone can check this policy by reading it, or by viewing a page's source in their browser.

## What is not on this site

- No user accounts or login of any kind
- No analytics, tracking pixels, or advertising code
- No cookies
- No comment sections, quizzes, or file uploads
- No embedded videos or social media widgets

## The Calendar page and jsDelivr

The Calendar page draws its month and list views with [FullCalendar](https://fullcalendar.io/), an open source library. It loads that library from [cdn.jsdelivr.net](https://www.jsdelivr.com/), a public code host, instead of from this site. When the Calendar page opens, your browser asks jsDelivr for the files, so jsDelivr, and the network that serves it, can see your IP address, your browser type and which page asked, as with any request. Nothing you do on the calendar is sent anywhere. The other pages do not load code from other sites.

## What the Year page keeps in your browser

When you use the legend on the [Year page](/year/) to hide a category, or switch the months to read across, the page remembers that choice so it is still there next time. It stores two small items in your browser's local storage, named `rov-year-hidden` and `rov-year-rows`. They hold only the category names you hid and a 0 or 1. They stay on your own device, are never sent anywhere, and are not cookies. You can remove them at any time through your browser's site settings. The same choices also go into the address of the page (for example `?hide=ms`) so that a filtered link can be shared; that address is only seen by whoever you send it to.

## Events and the program's Google Calendar

The events shown here are entered by the teacher. The program also keeps a Google Calendar, which you can open or subscribe to from Google. That calendar belongs to Google's service and is covered by Google's privacy policy, not this one. This site does not read it. An event can also have a picture, shown on the Newsletter page. If a picture is hosted on another site, your browser requests it from there. None of the current events has one.

## Hosting and standard web server logs

This site is hosted by GitHub, Inc. through GitHub Pages. Like any web host, GitHub's infrastructure processes basic connection information (such as IP address, browser type and requested page) to deliver files. That is standard web server operation by the hosting provider. It is not collected or seen by whoever writes this site's content. GitHub's handling of that information is described in [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement), which governs GitHub's infrastructure, not this policy.

## Student information

This site collects no student-identifiable information and stores no grades, assignments or student work on any server. The pages about how the class runs are instructional material, not records about any individual student. Because it collects no personally identifiable student information, its use does not implicate the disclosure or consent requirements of the Family Educational Rights and Privacy Act (FERPA).

## Links to other sites

Some pages link to outside resources, such as Google Docs templates, Google Calendar, the MATE ROV Competition site and the companion sites [rov.porttack.com](https://rov.porttack.com), [rovsim.porttack.com](https://rovsim.porttack.com) and [learn.porttack.com](https://learn.porttack.com). Those sites have their own privacy practices, which this policy does not cover.

## Children's privacy

Because this site collects no personal information from any visitor, it does not knowingly collect personal information from children under 13. There is no consent mechanism because there is nothing to consent to.

## Changes to this policy

If this site ever adds something that changes what is described above (reading events from a spreadsheet, a form, a comment system, analytics, an embedded video or similar), this page will be updated first, with a new effective date, before that feature goes live. The history of this page is public in the [site's repository](https://github.com/porttack/slvrov/commits/main/privacy.md).

## Questions

Questions about this policy can be filed as an issue on the [public repository for this site](https://github.com/porttack/slvrov/issues), or sent to the email address in this site's footer.
