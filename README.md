<h1 align="center">ScanToNAS</h1>
<p align="center"><b>Scan paper documents to PDF and send them straight to your own NAS. No cloud in between.</b></p>
<p align="center"><a href="https://play.google.com/store/apps/details?id=eu.scantonas.app">Get it on Google Play</a></p>

<p align="center">![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white) ![CameraX](https://img.shields.io/badge/CameraX-3DDC84?style=for-the-badge&logo=android&logoColor=white) ![SMB](https://img.shields.io/badge/SMB-555555?style=for-the-badge)</p>

## The product

ScanToNAS turns your phone into a document scanner for your home or office NAS. Take a photo, crop it, and the PDF lands in the right shared folder over an encrypted SMB connection.

## What I built

- **Native Android app** in Kotlin and Jetpack Compose with CameraX capture, corner cropping and page review.
- **Memory-efficient PDF engine** that streams the original JPEG data into the PDF.
- **Robust upload queue** with retries, background processing and encrypted SMB transfer; local files are only removed after a confirmed upload.
- Automated unit and device tests on old and new Android versions, plus the product website.

## Screenshots

<p align="center"><img src="screenshots/en-camera.png" width="230"> <img src="screenshots/en-crop.png" width="230"> <img src="screenshots/en-overview.png" width="230"></p>

---

### About me

I'm **Martin**, a freelance developer from the Netherlands. I build Android apps, websites, dashboards and API integrations, from idea to live product.

[martnl.nl](https://www.martnl.nl) · [All projects](https://github.com/martnl5)

<sub>Source code for this product is private. Happy to walk you through it in writing.</sub>
