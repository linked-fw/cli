---
'@_linked/cli': minor
---

A new ontology package's template carries the ontology's metadata. `buildPackageFiles(name, 'ontology', {ontology, author})` and `linked create-package`, `create-ont-package` and `create-ontology` (`--title`, `--description`, `--prefix`, `--creator`, `--maintainer`, `--status`) write it into `src/data/<name>.ttl`: `dcterms:title` (default: the name in words), `dcterms:description`, `vann:preferredNamespacePrefix` (default: the name; also the generated modules' `suggestedPrefix`), `dcterms:creator`, `schema:maintainer` (default: the creator) and `adms:status` (default: `core:Draft`). On a terminal the title, description and prefix no flag gave are asked; `--yes` (`-y`) asks nothing and uses flags and defaults only.

`create-package`, `create-ont-package` and `create-asset-package` take `--author-name`, `--author-email` and `--author-url` for `package.json` `author` (default `url`: the ontology's creator). `description` defaults to the ontology's. What is not given stays empty for you to fill in. The data file's unused `dc:` prefix is gone, and `.npmignore` ends in a newline.
