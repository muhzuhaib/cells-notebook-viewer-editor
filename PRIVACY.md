# Privacy Policy

**Cells - Notebook Viewer and Editor**
Version 1.0, 18 August 2026
Vendor: **Muhammad Zuhaib Zahid**

## The short version

**The plugin collects nothing.** It has no telemetry, no analytics, no crash reporting and no
network communication of its own. Your notebooks, their code, their outputs and their file names
never leave your machine.

This matters more here than it does for most plugins. A notebook carries its outputs inside the file
itself, and an output is very often a table of real records, a plot of them, or a connection string
somebody printed while debugging. None of it is read by anyone but you.

## What that means in detail

- **Your files.** Cells opens, reads and saves `.ipynb` files entirely on your own computer, using
  the IDE's own file access. Nothing about them, including code, outputs, cell metadata, kernel
  information, file names, folder paths or size, is transmitted, stored elsewhere or seen by the
  Vendor.
- **No kernel, and therefore no connection.** Cells does not start, attach to or talk to a Jupyter
  kernel or a notebook server. There is no path by which the contents of a notebook could be sent
  anywhere, even accidentally.
- **Local files only.** The plugin opens files on your own disk. It has no connection to a remote
  notebook service or object store.
- **No usage tracking.** The plugin does not record which features you use, how often you open it,
  or anything about your projects.
- **No accounts.** The plugin asks you for no personal information and has no sign-in of its own.
- **No bundled libraries.** Cells ships no third-party code at all, so there is nothing inside it
  that could collect anything on its own behalf. See `THIRD-PARTY.md`.

## What the Vendor does receive

Only what you choose to send:

- **A purchase.** JetBrains sells the plugin as merchant of record and shares with the Vendor the
  sales information needed to be paid and to comply with tax law. What JetBrains collects at
  purchase is covered by the [JetBrains Privacy Policy](https://www.jetbrains.com/legal/docs/privacy/privacy.html).
- **Support you initiate.** If you email the Vendor or open an issue on the public issue tracker,
  the Vendor receives what you write, including any file you choose to attach. **Please do not
  attach a notebook containing real data.** A cut down notebook that still shows the problem, or a
  screenshot with the values blanked, is almost always enough to reproduce it, and the issue
  template asks for exactly that.

## Licence validation

Checking that a licence or trial is valid is performed by **the JetBrains IDE**, not by this plugin,
using JetBrains' own licensing service. That exchange is governed by JetBrains' terms and privacy
policy.

## Changes

If this policy ever changes, the revised version will be published at this address with a new date
at the top.

## Contact

Questions about this policy: Muhammad Zuhaib Zahid, via the email address on the JetBrains
Marketplace vendor profile for Cells - Notebook Viewer and Editor, or by opening an issue on the
public issue tracker linked from the Marketplace listing.
