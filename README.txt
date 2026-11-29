VIVEK M B — PERSONAL PORTFOLIO
================================

FILES
- index.html : website structure and portfolio content
- style.css  : responsive dark theme and layout
- script.js  : mobile navigation and footer year

BEFORE PUBLISHING
1. Open index.html and replace YOUR_EMAIL@example.com with your real email.
2. Replace the LinkedIn and GitHub profile links with your own profile URLs.
3. Confirm the degree title, study years and diploma details.
4. Add only certifications and achievements you have actually completed.
5. Add GitHub repository links to the project cards if you want them clickable.
6. Review all project descriptions and edit anything that does not match your work.

RUN LOCALLY
Open this folder in VS Code. Right-click index.html and choose "Open with Live Server"
(if the Live Server extension is installed), or open index.html directly in a browser.

DEPLOY TO AMAZON S3
1. Create a general purpose S3 bucket with a globally unique name.
2. Upload index.html, style.css and script.js to the bucket root.
3. In Properties > Static website hosting, choose Enable and set Index document
   to index.html. Save changes.
4. For the simple S3 website endpoint method required for this assignment, open
   Permissions > Block public access (bucket settings) and edit the bucket-level
   setting to allow public access. This is less secure than CloudFront; use a
   dedicated bucket containing only public website files.
5. Add a bucket policy granting only s3:GetObject to public visitors. Replace
   YOUR_BUCKET_NAME with the exact bucket name:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}

6. Copy the S3 Static website hosting endpoint shown in Properties and open it
   in a browser. The S3 website endpoint uses HTTP.
7. For HTTPS and stronger security, use CloudFront with Origin Access Control
   and keep S3 Block Public Access enabled instead of making the bucket public.

IMPORTANT
- Never put AWS access keys, secret keys, passwords or private documents in this
  website bucket.
- Public-read policy means anyone on the internet can read the uploaded objects.
- S3 static website hosting serves static HTML/CSS/JavaScript. It does not run
  Python/Flask or provide a backend database.
