# TEHIK IG template

TEHIK look (logo, colours, header) for FHIR implementation guides, based on HL7's
[`fhir2.base.template`](https://github.com/HL7/ig-template-base2).

## Use in an IG

In the IG's `ig.ini`, with the [latest release](https://github.com/TEHIK-EE/ig-template/releases/latest) tag:

```ini
template = https://github.com/TEHIK-EE/ig-template/tree/v1.0.2
```

The IG Publisher downloads the template at that tag. Do not copy the template into the IG.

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

1. If the IGs should get a newer HL7 base, update the version of `fhir2.base.template` in
   [package/package.json](package/package.json). Use a released version, not `current`.
2. Set `version` in [package/package.json](package/package.json), commit and push.
3. Create the release, which also creates the tag: `gh release create v<version> --generate-notes`, e.g. `v1.1.0`.
   Never move or delete a tag.
4. IGs switch to the new tag in their `ig.ini`. Published IG versions keep the look they were built with.

## Contents

- `package/package.json`: template id, version and base template
- `content/assets/`: CSS and images, copied into the IG's `assets/`
- `includes/_append.*.html`: added to the base template's header and CSS fragments
- `includes/inline-svg.html`: shows a rendered SVG in a page: `{% include inline-svg.html file="sample.svg" %}`

Add only files with these extensions: `.html`, `.css`, `.png`, `.jpg`, `.svg`, `.md`, `.json`.
Other files make the IG Publisher treat the template as untrusted.
