# Palm Recognition documentation

Palm Recognition handles attendance and room entry by palm lines, using an ordinary camera. All processing happens on the device, in the browser; tilted, dark, blurred or distant palms are refused with guidance; matching uses classic Gabor filters rather than a trained recognition model; and enrolment asks for consent and a retention period. It has been measured on synthetic palms only, so the results do not apply to real people, and it is not a security product.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://palmrecognition.vercel.app) in a browser.
- Watch the [promo video](../assets/demo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- All processing on the device, in the browser
- Tilted, dark, blurred or distant palms are refused with guidance
- Classic Gabor-filter matching, no trained recognition model
- Consent and a retention period at enrolment

## Platforms and technology

| | |
|---|---|
| Version | 0.1.0 |
| Category | Tools |
| Platforms | Web |
| Built with | React, TypeScript, MediaPipe |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
