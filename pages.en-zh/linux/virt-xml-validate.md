# virt-xml-validate

## English introduction

> Validate `libvirt` XML files against a schema.
> If a schema is not specified, the schema is determined by the root element in the XML file.
> More information: <https://libvirt.org/manpages/virt-xml-validate.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Validate an XML file against a specific schema:

`virt-xml-validate {{path/to/file.xml}} {{schema}}`

- EN (no matching Chinese example): Validate the domain XML against the domain schema:

`virt-xml-validate {{path/to/domain.xml}} domain`
