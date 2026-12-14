---
description: >-
  StepUp RepRep 4.2 is the last release of the package,
  whose features have moved to three smaller packages for documents, data and notebooks.
  This page lists the replacements, explains why, and what is no longer supported.
---

<!--
SPDX-FileCopyrightText: 2026 Toon Verstraelen <Toon.Verstraelen@UGent.be>
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Package Split

!!! warning "StepUp RepRep 4.2 is the final release."

    There will be no further releases of StepUp RepRep.
    Fixes and new features will only appear in the packages that replace it.

## Replacements

The features of StepUp RepRep have moved to three smaller packages:

- [StepUp Data][data-docs] ([source][data-repo]): inventories, ZIP files and Zenodo.
- [StepUp Notebook][notebook-docs] ([source][notebook-repo]): Jupyter notebooks.
- [StepUp Report][report-docs] ([source][report-repo]): documents, figures and PDF files.

StepUp Data accepts the files written by StepUp RepRep 4.2 unchanged,
such as inventories and Zenodo configuration files.
Its [migration guide][migration] lists the functions, commands and modules to rename.

[data-docs]: https://reproducible-reporting.github.io/stepup-data/
[data-repo]: https://github.com/reproducible-reporting/stepup-data
[migration]: https://reproducible-reporting.github.io/stepup-data/reference/migration_from_reprep/
[notebook-docs]: https://reproducible-reporting.github.io/stepup-notebook/
[notebook-repo]: https://github.com/reproducible-reporting/stepup-notebook
[report-docs]: https://reproducible-reporting.github.io/stepup-report/
[report-repo]: https://github.com/reproducible-reporting/stepup-report

## Why

StepUp RepRep groups unrelated tools for historical reasons.
Everyone who installs it also gets heavy dependencies, such as Jupyter and WeasyPrint,
even when they only need a small part of its features.
The smaller packages have a clearer purpose,
and are easier to install, to maintain and to extend.

## No Longer Supported

The following features are deprecated in 4.2 and will not move to the new packages:

- [`wrap_git()`][stepup.reprep.api.wrap_git] and `srr-wrap-git`
- [`execute_papermill()`][stepup.reprep.api.execute_papermill] and `srr-execute-papermill`
- [`convert_mutool()`][stepup.reprep.api.convert_mutool]
  and [`convert_mutool_png()`][stepup.reprep.api.convert_mutool_png]
- [`convert_odf_pdf()`][stepup.reprep.api.convert_odf_pdf]
- `srr-normalize-pdf`

The [changelog](changelog.md) explains how to replace each of them.
Moving away from these features first makes the migration to the new packages easier.
