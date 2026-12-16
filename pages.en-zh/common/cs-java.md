# cs java

## English introduction

> The java and java-home commands fetch and install JVMs. The java command runs them too.
> More information: <https://get-coursier.io/docs/cli-java>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Call the java version by using coursier:

`cs java -version`

- EN (no matching Chinese example): Call a specific java version with custom properties using coursier:

`cs java --jvm {{jvm_name}}:{{jvm_version}} -Xmx32m -X{{another_jvm_opt}} -jar {{path/to/jar_name.jar}}`

- EN (no matching Chinese example): List all the available JVM in the coursier default index:

`cs java --available`

- EN (no matching Chinese example): List all the installed JVM in the system with his own location:

`cs java --installed`

- EN (no matching Chinese example): Set the a specific JVM as one-off "default" for the shell instance:

`cs java --jvm {{jvm_name}}:{{jvm_version}} --env`

- EN (no matching Chinese example): Revert the changes for the default JVM settings:

`eval "$(cs java --disable)"`

- EN (no matching Chinese example): Set a specific JVM as default for the whole system:

`cs java --jvm {{jvm_name}}:{{jvm_version}} --setup`
