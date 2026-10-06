# YouTube Link

**Part 3 demo video:** https://www.youtube.com/watch?v=cL4AlFdA0dI

The video documents the full Part 3 deployment and walkthrough (6:33):

- **0:00–3:24 — S3 deployment:** creating the bucket `cs651-project1-part3-roomwise-20261005-ppatel-v2` (us-east-1), disabling Block Public Access, attaching the public-read `s3:GetObject` bucket policy, enabling static website hosting, uploading the 20 site files, and opening the live site with the S3 website URL visible. Setup issues are discussed: the first bucket attempt had to be redone, and S3's default-deny returns 403 until public access is opened.
- **3:24–6:33 — App walkthrough:** all five Roomwise pages on the deployed S3 site, the React room planner (select, drag, rotate, dimension editing, overlap and door-swing validation, save layout), sign-in / create-account with React state transfer, plus the design system, Bootstrap 5.3.3 usage, and custom JavaScript interactions.
