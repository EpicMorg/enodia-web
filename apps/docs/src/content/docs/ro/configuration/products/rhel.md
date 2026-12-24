---
title: Red Hat Enterprise Linux
description: Configurarea enodia pentru a sonda RHEL prin SSH.
---

Face parte din familia [Identificarea sistemului de operare prin SSH](/ro/configuration/products/ssh-os-probes/)
— consultați pagina respectivă pentru mecanismul comun, credențiale și
verificarea cheii de gazdă. Verifică câmpul `ID` din `/etc/os-release`.

```yaml
targets:
  - id: rhel-host
    product: rhel
    address: host.example.com
    credentials: linux-host-ssh
```

Verificat live pe `registry.redhat.io/ubi9` (Universal Base Image,
imaginea gratuită proprie a Red Hat): `ID=rhel`, `VERSION_ID="9.8"`.

## Corelare CVE

Se corelează **per pachet instalat** cu OVAL-ul Red Hat pentru versiunea majoră a gazdei (`rhel-<N>.oval.xml.bz2`, în `cve.oval.path`), nu după versiune. Sonda listează, de asemenea, pachetele binare instalate (`rpm -qa`, cu fluxul de module AppStream al fiecărui pachet) și citește `uname -r`/`-m`/`-v` în aceeași interogare SSH — stocate ca `packages` și `modules` ale observației, respectiv `extra.kernelRelease`, `extra.arch`, `extra.kernelVersion`. Dintre mai multe kerneluri instalate, se compară cel care rulează. Sunt raportate doar CVE-urile care au o corecție mai nouă decât ce este instalat, câte o constatare per pachet, cu link către RHSA-ul său. Pachetele din [depozite terțe](/ro/cve/#pachete-terțe) sunt raportate în schimb ca neacoperite. Consultați [Corelare CVE](/ro/cve/#cve-uri-la-nivel-de-pachet-pentru-distribuțiile-linux).

## Rezolvatorul ciclului de viață

`endoflife:rhel`.
