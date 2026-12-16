# bundletool dump

## English introduction

> Command-line tool to manipulate Android Application Bundles.
> More information: <https://developer.android.com/studio/command-line/bundletool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the `AndroidManifest.xml` of the base module:

`bundletool dump manifest --bundle={{path/to/bundle.aab}}`

- EN (no matching Chinese example): Display a specific value from the `AndroidManifest.xml` using XPath:

`bundletool dump manifest --bundle={{path/to/bundle.aab}} --xpath={{/manifest/@android:versionCode}}`

- EN (no matching Chinese example): Display the `AndroidManifest.xml` of a specific module:

`bundletool dump manifest --bundle={{path/to/bundle.aab}} --module={{name}}`

- EN (no matching Chinese example): Display all the resources in the application bundle:

`bundletool dump resources --bundle={{path/to/bundle.aab}}`

- EN (no matching Chinese example): Display the configuration for a specific resource:

`bundletool dump resources --bundle={{path/to/bundle.aab}} --resource={{type/name}}`

- EN (no matching Chinese example): Display the configuration and values for a specific resource using the ID:

`bundletool dump resources --bundle={{path/to/bundle.aab}} --resource={{0x7f0e013a}} --values`

- EN (no matching Chinese example): Display the contents of the bundle configuration file:

`bundletool dump config --bundle={{path/to/bundle.aab}}`
