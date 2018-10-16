## About Imhotep Builders

Imhotep Builders are integration tools that process data into an Imhotep dataset, by either:
* generating TSVs and uploading them with the [Imhotep TSV Uploader](http://opensource.indeedeng.io/imhotep/docs/quick-start/#imhotep-tsv-uploader) (recommended), or
* [writing Flamdex](https://github.com/indeedeng/imhotep/blob/master/imhotep-server/src/main/java/com/indeed/flamdex/simple/SimpleFlamdexDocWriter.java) indexes directly (advanced)

This page contains a list of all open source builders for Imhotep.

## Builder Directory

| Name | Source Code | Docs | Description |
| ---- | ----------- | ---- | ----------- |
| Jira Builder | [imhotep-builder-jira](https://github.com/indeedeng/imhotep-builder-jira) | [README](https://github.com/indeedeng/imhotep-builder-jira/blob/master/README.md) | Creates/updates an Imhotep dataset based on from actions taken in an instance of JIRA. Each document in an index is a single action (create, update, or comment) taken on an issue. |

---

##### Permalink: https://go.indeed.com/imhotep-builders
