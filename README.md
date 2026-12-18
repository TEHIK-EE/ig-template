# TEHIK IG template

TEHIK look (logo, colours, header) for FHIR implementation guides, based on HL7's
[`fhir2.base.template`](https://github.com/HL7/ig-template-base2).

## Use in an IG

In the IG's `ig.ini`, with the [latest release](https://github.com/TEHIK-EE/ig-template/releases/latest) tag:

```ini
template = https://github.com/TEHIK-EE/ig-template/tree/v1.1.0
```

The IG Publisher downloads the template at that tag on every build. Do not copy the template into the IG.
Always name a release tag: a branch changes under the IG, and the repository URL alone doesn't work (the IG Publisher
then looks for a `master` branch, and this repository has `main`).

## Check changes locally

Build an IG, e.g. [ig-ee-starter](https://github.com/TEHIK-EE/ig-ee-starter), with your local copy of the template.
Requires docker (or another OCI container tool).

1. Check out the IG next to this repository:

   ```bash
   git clone https://github.com/TEHIK-EE/ig-ee-starter.git
   cd ig-ee-starter
   ```

2. In its `ig.ini`, set `template = ../ig-template` (do not commit this change).

3. Allow the IG Publisher to use a template outside the IG's folder: add `"allow-template-overrides": true` to
   `~/.fhir/fhir-settings.json`. If the file doesn't exist, create it:

   ```json
   { "allow-template-overrides": true }
   ```

4. Download the IG Publisher and build:

   ```bash
   curl -L https://github.com/HL7/fhir-ig-publisher/releases/latest/download/publisher.jar -o input-cache/publisher.jar --create-dirs
   mkdir -p ~/.fhir/packages
   docker run --rm -it -w /work/ig -v "$PWD":/work/ig -v "$PWD/../ig-template":/work/ig-template \
     -v ~/.fhir:/home/publisher/.fhir hl7fhir/ig-publisher-base:latest \
     java -jar input-cache/publisher.jar -ig . -tx https://term.tehik.ee/fhir/
   ```

5. Open `output/index.html`. After changing the template, run the build again.

## Release

The tag is what IGs use; `version` in [package/package.json](package/package.json) is what the IG Publisher reports
(the IG's QA page lists `ee.tehik.template#<version>`). The two must always match: tag `v1.2.0` has version `1.2.0`.

1. If the IGs should get a newer HL7 base, update the version of `fhir2.base.template` in
   [package/package.json](package/package.json). Use an exact released version, never `current`: HL7's own templates
   say `current` only because their release tool replaces it with a version, and nothing does that here.
2. Set `version` in [package/package.json](package/package.json) to the new version (see [Versions](#versions)),
   commit and push.
3. Create the release from `main`. The tag is made from `version`, so the two can't differ:

   ```bash
   gh release create "v$(jq -r .version package/package.json)" --target main --generate-notes
   ```

   If it says the tag exists, step 2 was missed. Tags `v*` can't be moved or deleted (a repository rule).
4. IGs switch to the new tag in their `ig.ini`. Published IG versions keep the look they were built with.

### Versions

[Semantic versioning](https://semver.org/), from the point of view of an IG that uses the template:

- **major** (`2.0.0`): an IG must change something to keep building, e.g. an include or parameter is removed, or the
  base template goes to a new major version
- **minor** (`1.2.0`): what readers see changes, e.g. new colours, header or styles, or a new base template minor version
- **patch** (`1.1.1`): fixes that don't change the intended look

Tag `v1.1.0` was released with `version` `1.0.2` in package.json, so IGs built with it report the template as
`1.0.2`.

## Contents

- `package/package.json`: template id, version and base template
- `content/assets/`: CSS and images, copied into the IG's `assets/`
- `includes/_append.*.html`: added to the base template's header and CSS fragments
- `includes/inline-svg.html`: shows a rendered SVG in a page: `{% include inline-svg.html file="sample.svg" %}`

Add only files with these extensions: `.html`, `.css`, `.png`, `.jpg`, `.svg`, `.md`, `.json`.
Other files make the IG Publisher treat the template as untrusted.
