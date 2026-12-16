# in-toto-run

## English introduction

> Generating link metadata while carrying out a supply chain step.
> More information: <https://in-toto.readthedocs.io/en/latest/command-line-tools/in-toto-run.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Tag a git repo and signing the resulting link file:

`in-toto-run -n {{tag}} --products {{.}} -k {{key_file}} -- {{git tag v1.0}}`

- EN (no matching Chinese example): Create a tarball, storing files as materials and the tarball as product:

`in-toto-run -n {{package}} -m {{project}} -p {{project.tar.gz}} -- {{tar czf project.tar.gz project}}`

- EN (no matching Chinese example): Generate signed attestations for review work:

`in-toto-run -n {{review}} -k {{key_file}} -m {{document.pdf}} -x`

- EN (no matching Chinese example): Scan the image using Trivy and generate link file:

`in-toto-run -n {{scan}} -k {{key_file}} -p {{report.json}} -- {{/bin/sh -c "trivy -o report.json -f json <IMAGE>"}}`
