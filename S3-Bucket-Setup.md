# S3 Bucket Setup

The current site uses the university Learner Lab bucket `cs651-roomwise-lcho-fd7932e` in `us-east-1`. The steps and screenshots below document the original Part 3 deployment shown in the video.

## 1. Create the bucket

S3 console → Create bucket. Name (globally unique):
`cs651-project1-part3-roomwise-20261005-ppatel-v2`, region `us-east-1`
(N. Virginia).

![Bucket list](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/raw/main/screenshots/01-bucket-list.jpg)

## 2. Open public access

S3 blocks all public access by default. **Permissions** → *Block public access*
→ Edit → uncheck all four settings → type `confirm`.

![Block public access](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/raw/main/screenshots/02-block-public-access.jpg)

## 3. Attach the public-read bucket policy

**Permissions** → *Bucket policy* → Edit. Grants `s3:GetObject` to everyone:

![Policy saved](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/raw/main/screenshots/03-bucket-policy.jpg)

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::cs651-project1-part3-roomwise-20261005-ppatel-v2/*"
  }]
}
```

## 4. Enable static website hosting

**Properties** → *Static website hosting* → Enable, index document
`index.html`. S3 returns the website endpoint URL — the public address.

![Static website hosting](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/raw/main/screenshots/04-static-hosting.jpg)

## 5. Upload the site

Upload the contents of `CS651_Part1_Launchpad/dist/` (compiled site — Node is
build-time only): `index.html`, `app.html`, `login.html`, `about.html`,
`contact.html`, `assets/`, `images/`.

![Upload files](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/raw/main/screenshots/05-upload-files.jpg)

![Upload succeeded](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/raw/main/screenshots/06-upload-succeeded.jpg)

## 6. Verify

**Properties** → *Bucket website endpoint* link. Roomwise loads with the S3 URL
visible in the address bar:

![Site live](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/raw/main/screenshots/07-site-live.jpg)

**Live URL:** http://cs651-roomwise-lcho-fd7932e.s3-website-us-east-1.amazonaws.com/

## Issues hit

- First bucket attempt had to be redone (hence the `-v2` bucket name).
- S3 default-deny → 403 Forbidden until *both* Block Public Access is off
  *and* the public-read bucket policy is attached.

## Cost

Effectively $0 for this project (course Learner Lab; public pricing would be
fractions of a cent/month — ~$0.023/GB storage, ~$0.005 per 1,000 PUTs,
~$0.0004 per 1,000 GETs, first 100 GB/month transfer free). See the main
README for the full breakdown.
