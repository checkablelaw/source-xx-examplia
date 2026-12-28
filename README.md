# Examplia

**A test Source with invented law.** Examplia isn't a country, the Paper Lantern Act isn't law, and no publisher ever published it. Checkable Law uses this repository to test how a Source is added, checked and imported.

It holds one dataset, `datasets/examplia`: one act with four editions, from 2022 to 2025. Its addresses end in `.invalid`, so they never resolve. The original files are in the repository for that reason.

The [Source check](.github/workflows/source-check.yml) builds the dataset and compares the reader's answers with `datasets/examplia/tests/cases.toml`. A green check shows that the files are the recorded ones. It says nothing about real law.

To build your own Source, start from [source-template](https://github.com/checkablelaw/source-template).

[The notice](NOTICE) names the licences.
