# Bito License Server (Kustomize) — License

Copyright (c) 2026 Bito Inc. All rights reserved.

This repository and the packages published in its Releases, including the Helm chart they contain (together, the "Package"), are proprietary software of Bito Inc. ("Bito"). The Package is licensed, not sold.

## 1. Who may use the Package

You may use the Package only if your organization has a current subscription or written agreement with Bito for self-hosted Bito Code Review Agent, Bito AI Architect, or both (the "Agreement"). If the Agreement has terms that differ from this file, the Agreement applies.

## 2. What you may do

Under the Agreement, and for your organization's internal use, you may:

1. Download the Package and install it on infrastructure that you own or control.
2. Copy and change the example overlays, and write your own overlay, patches and Ingress, to set up and run your license server (your "Configuration").
3. Keep the Package and your Configuration in your private repositories, and make copies for backup, testing and disaster recovery.
4. Let your employees and contractors do these things on your behalf. You are responsible for what they do.

## 3. What you may not do

Unless Bito agrees in writing, you may not:

1. Give, sell, rent, publish or sublicense the Package, or a changed copy of it, to anyone outside your organization.
2. Change the Package's base (`kustomize/base/`), components, Helm chart or scripts, except as its documentation describes.
3. Reverse engineer, decompile or disassemble the Bito container images, except where the law allows it despite this limit.
4. Change, copy or share license keys, or remove, disable or work around the license checks or the install limit.
5. Remove or change copyright, license or trademark notices.
6. Use the Package to build a product that competes with Bito.

## 4. Your Configuration and your data

Your Configuration settings and the data in your license server's database belong to you. Bito keeps all rights in the Package and in the license keys it issues.

## 5. Documentation

Anyone may read the documentation in this repository (`README.md` and `docs/`). You may copy it within your organization to install and run the Package.

## 6. Third-party software

The Package uses third-party open-source software, which stays under its own license. See [COPYRIGHT.txt](COPYRIGHT.txt). Nothing in this file limits your rights under those licenses.

## 7. End of the license

This license ends when the Agreement ends, or if you break this license and do not fix the breach within 30 days after Bito tells you. When it ends, stop using the Package and delete your copies, except for copies the law requires you to keep.

## 8. No warranty and limit of liability

Except as the Agreement states, the Package is provided "AS IS", without warranty of any kind, express or implied, including the warranties of merchantability, fitness for a particular purpose and non-infringement. Except as the Agreement states, Bito is not liable for any claim, damages or other liability arising from the Package or its use.

## 9. Contact

Questions about this license: [support@bito.ai](mailto:support@bito.ai).
