# IIIF Animal Crossing Art Generator

An unofficial revival and extension of Getty's original Animal Crossing Art Generator.

This project demonstrates how IIIF can be used to transform digitized artworks and cultural heritage materials into custom designs for Animal Crossing.

## Features

- Import images using IIIF Presentation API 2.x manifests.
- Select individual canvases from multi-page manifests.
- Crop images and convert them into Animal Crossing patterns.
- Generate downloadable QR codes in the browser.
- Display source attribution and rights information where available.

## About this version

This version restores the original application by replacing unavailable dependencies and updating selected libraries. It also extends the original functionality to support multi-page IIIF resources.

Legacy analytics and external pattern-sharing API calls have been disabled.

## Credits

- [Getty's original Animal Crossing Art Generator](https://github.com/thegetty/ACNLPatternTool)
- [Animal Crossing Pattern Tool](https://acpatterns.com)
- [IIIF](https://iiif.io/)

## Rights and licenses

The original source code is distributed under the WTFPL. Third-party libraries retain their respective licenses.

Images and metadata remain subject to the rights statements and terms of use of their respective providers.

This project is an independent, experimental demonstration and is not affiliated with or endorsed by Getty or Nintendo.

## Limitations

This application uses a legacy software architecture, including Vue 2. Compatibility depends on the IIIF provider's implementation and cross-origin access policies.
