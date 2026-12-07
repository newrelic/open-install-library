# Generating a new release

Releases of this repository are not created by pushing a tag by hand. They are created by the
**Release: Orchestrate (OIL → CLI)** workflow in
[newrelic/newrelic-cli](https://github.com/newrelic/newrelic-cli/actions/workflows/release-orchestrate.yml);
run it with "Include Open Install Library release" checked. It creates the GitHub Release with
`recipes.zip` and its `recipes.zip.sha256`, tags this repository, and the publish workflow in
that repository uploads the files to S3 with short-lived credentials. The release version is the
CLI version.

After a release is published, the recipe service will pick up the change the next time it refreshes the cache.
