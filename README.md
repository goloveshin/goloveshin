I write C++ (C++20 and newer).

## What I work on

### Galimatron: one versioned description, everything generated from it

<p align="center">
  <a href="https://github.com/goloveshin/galimatron"><img src="art/galimatron-banner.svg" alt="Galimatron" width="400"></a>
</p>

A command-line tool that keeps one versioned description of your data in plain-text `.gal` files, edits it with a Wizard, and compiles it to XML. Your XSLT (Saxon) turns that XML into code, docs or test data.

**About the project (by the author):**

- **Elapsed time:** ~3 years.
- **Full-time effort:** not precisely tracked, but approximately 6 months.
- **Manual work (from scratch):** ~80%. The final parts were completed with the help of AI (Cursor/Grok).
- **Documentation:** created using Claude Sonnet, then refined.
- **Key detail:** 50% of the time was spent on R&D.

| repo | what it is |
| --- | --- |
| [galimatron](https://github.com/goloveshin/galimatron) | The tool itself (C++). Hashes seal closed versions; the Wizard edits `.gal` files for you. |
| [galimatron_doc](https://github.com/goloveshin/galimatron_doc) | Documentation: <https://goloveshin.github.io/galimatron_doc/> |
| [galimatron_hello](https://github.com/goloveshin/galimatron_hello) | A minimal GaL project to check the installation. |
| [galimatron_vscode_ext](https://github.com/goloveshin/galimatron_vscode_ext) | VS Code extension: `.gal` syntax highlighting and a command that runs Galimatron. |

### Small C++ libraries

| repo | what it is |
| --- | --- |
| [leaf_spy](https://github.com/goloveshin/leaf_spy) | Header-only wrapper around Boost.LEAF. One extra catcher, the Spy, sees any set of types in an exception. [Docs](https://goloveshin.github.io/leaf_spy_doc/) |
| [multi_index_lookup](https://github.com/goloveshin/multi_index_lookup) | Header-only wrapper around Boost.MultiIndex: find, range, modify and erase by index tag. [Docs](https://goloveshin.github.io/multi_index_lookup_doc/) |
| [virtual_filesystem](https://github.com/goloveshin/virtual_filesystem) | A `std::function` stand-in for `std::filesystem`, so a test can replace any call. It has one error handler, a call logger and a content filter. [Docs](https://goloveshin.github.io/virtual_filesystem_doc/) |

### Hardware / CAD

| repo | what it is |
| --- | --- |
| [car_box](https://github.com/goloveshin/car_box) | Aluminium trunk organizer for a Jeep Cherokee XJ, designed in SolidWorks. [Page](https://goloveshin.github.io/car_box/) |
| [car_box_2](https://github.com/goloveshin/car_box_2) | The same idea for a Jeep Commander. [Page](https://goloveshin.github.io/car_box_2/) |

### Older

| repo | what it is |
| --- | --- |
| [label_ci](https://github.com/goloveshin/label_ci) | An example of building third-party libraries (CMake), 2020. |
| [old_ci](https://github.com/goloveshin/old_ci) | An example of organizing third-party libraries, 2020. |

## Tech

![C++](https://img.shields.io/badge/C%2B%2B-20%2F23-00599C?logo=cplusplus&logoColor=white)
![Boost](https://img.shields.io/badge/Boost-LEAF%20%7C%20MultiIndex-blue)
![XSLT](https://img.shields.io/badge/XSLT-Saxon-orange)
![SolidWorks](https://img.shields.io/badge/SolidWorks-CAD-red)
