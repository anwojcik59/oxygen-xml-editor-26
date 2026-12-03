<h1 align="center">Oxygen XML Editor 26 - XML Authoring and Development Suite for Windows 10/11</h1>

<p align="center"><i>Oxygen XML Editor 26 is a professional authoring and development environment for XML-based documents, built by Syncro Soft for technical writers, documentation teams, and developers. It combines visual editing, schema validation, and XSLT/XQuery debugging in a single application so that structured content can be written, tested, and published without leaving one window.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2b8a3e?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Oxygen XML Editor 26 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://anwojcik59.github.io/oxygen-xml-editor-26/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Oxygen XML Editor 26

Oxygen XML Editor 26 is an XML authoring and development suite from Syncro Soft, the company behind the Oxygen XML line of products. It stands apart from general-purpose text editors and IDEs by treating XML as a first-class document format, with schema-aware editing, validation as you type, and dedicated views for XSLT, XQuery, and DITA rather than treating markup as plain text.

The program was built for people who work with structured documents on Windows: technical writers producing DITA or DocBook content, developers writing and debugging XSLT and XQuery transformations, and teams that need to validate XML against XSD, DTD, or RELAX NG schemas. It sits alongside an ordinary source control client, a build system, and a publishing pipeline, handling the editing and validation work while those other tools handle versioning and delivery.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x768 resolution | 1920x1080 or higher |
| Storage | 1 GB free space | 2 GB free space on an SSD |
| Java | Bundled JRE included | Bundled JRE included, or a current 64-bit JDK for advanced XSLT/XQuery work |

## What It Does

* Opens XML, XSL, XSD, DTD, DITA, and DocBook files in a schema-aware editor that validates content as you type.
* Renders XML documents in a visual author view so you can edit structured content without reading raw tags.
* Runs XSLT and XQuery transformations and steps through them in a debugger with breakpoints and variable inspection.
* Validates documents against XSD, DTD, RELAX NG, Schematron, and other schema languages and reports errors inline.
* Generates documentation and output from DITA maps and DocBook sources through built-in transformation scenarios.
* Compares two XML files side by side and shows the differences at the element and attribute level.
* Integrates with Git, SVN, and other version control systems so changes can be committed from inside the editor.

## Why It's Useful

XML files are readable in a plain text editor, but they are hard to work with there. A single misplaced tag or a missing closing bracket can break an entire document, and finding the problem by eye across hundreds of lines is slow. Oxygen validates against the schema as you type, so mistakes surface immediately instead of at build time.

DITA and DocBook projects involve many interlinked files, maps, and transformation scenarios. Assembling that by hand in a text editor means remembering which map includes which topic and running the right transformation with the right parameters. Oxygen keeps those pieces in one project view and runs the transformations from named scenarios you configure once.

XSLT and XQuery debugging is the other place the program earns its keep. Tracing a transformation by adding print statements and re-running it is tedious. The built-in debugger lets you set breakpoints and watch variables change step by step, which turns a slow guess-and-check loop into a short session.

## Getting Started

1. Download the Windows installer from the Syncro Soft website and run it, accepting the default install location unless you have a reason to change it.
2. Launch Oxygen XML Editor 26 and, when the welcome screen appears, choose Open to load an existing XML file or Create to start a new document from a template.
3. Open Options > Preferences > Editor and confirm the schema association settings so that new files validate against the correct schema automatically.
4. Open an XML file, make a small edit, and press Ctrl+Shift+V (or click the Validate button) to check it against its schema.
5. Open an XSLT file, click the Configure Transformation Scenario button, pick the built-in XSLT transformation, and run it to confirm the output appears in the results panel.

## Common Tasks

**Validate an XML file against its schema.** Open the file, then click the Validate button on the toolbar or press Ctrl+Shift+V. Oxygen matches the document to its declared schema and lists any errors in the results panel at the bottom.

**Debug an XSLT transformation.** Open the XSL stylesheet, click the Debug Scenario button, and choose the transformation scenario you want to trace. Set a breakpoint by clicking the gutter next to a line, then step through with F5 and watch the variables panel update.

**Publish a DITA map to PDF.** Open the DITA map in the DITA Maps Manager, click Configure Transformation Scenario, and select a PDF output preset. Press Apply Associated and the output appears in the results folder you configured.

**Compare two versions of a file.** Open the first file, then choose File > Compare Files and pick the second. Oxygen shows both documents side by side with insertions, deletions, and changes highlighted at the element level.

## FAQ

### Can Oxygen XML Editor 26 open very large XML files?

Yes. The editor includes a large-file mode that opens files of hundreds of megabytes without loading the full tree into memory, so you can inspect and edit them without freezing the interface.

### Does Oxygen XML Editor 26 support DITA 1.3 and DocBook 5?

Both are supported out of the box. The DITA Maps Manager and the DocBook transformation scenarios ship with frameworks for DITA 1.3 and DocBook 5, and you can add custom frameworks for other vocabularies.

### Can I use my own XSLT processor instead of the bundled one?

Yes. Open Options > Preferences > XML > XSLT/FO/XQuery > XSLT and add a custom processor by pointing Oxygen at the processor's JAR file and setting it as the default for the scenarios that need it.

### Does Oxygen XML Editor 26 work with Git?

It includes built-in support for Git, SVN, and Mercurial through the version control panel. You can stage, commit, and view history without leaving the editor, though many teams still use a separate client for complex branch operations.

## Notes

Oxygen XML Editor is a commercial product of Syncro Soft SRL. Windows is a trademark of Microsoft Corporation. Other product names mentioned here belong to their respective owners and are used for identification only.