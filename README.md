<h1>
⚠️ THIS EXTENSION PACK IS DEPRECATED ⚠️
<hr/>
</h1>

**Use [Kaoto](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto) 2.15 or later instead: it also includes the Camel Language Server features of Language Support for Apache Camel, which is deprecated too.** Read [Moving to Kaoto](#moving-to-kaoto) before you uninstall this pack.
<br/><br/>

<h1 align="center">
  <img width="125" height="125" src="https://raw.githubusercontent.com/camel-tooling/vscode-camel-extension-pack/main/icons/icon128.png">
  <br>
  Extension Pack for Apache Camel
</h1>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=redhat.apache-camel-extension-pack"><img src="https://img.shields.io/visual-studio-marketplace/v/redhat.apache-camel-extension-pack?style=for-the-badge" alt="Marketplace Version"/></a>
  <a href="https://github.com/camel-tooling/vscode-camel-extension-pack/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/camel-tooling/vscode-camel-extension-pack/main.yml?style=for-the-badge" alt="Main CI"></a>
  <a href="https://github.com/camel-tooling/vscode-camel-extension-pack/blob/main/LICENSE"><img src="https://img.shields.io/github/license/camel-tooling/vscode-camel-extension-pack?color=blue&style=for-the-badge" alt="License"/></a>
  <a href="https://camel.zulipchat.com/#narrow/stream/258729-camel-tooling"><img src="https://img.shields.io/badge/zulip-join_chat-brightgreen?color=yellow&style=for-the-badge" alt="Zulip"/></a>
</p><br/>

<p align="center">
This is the extension pack that brings common developer experience for <a href="http://camel.apache.org/">Apache Camel</a> in <a href="https://code.visualstudio.com/">Visual Studio Code</a>.
</p><br/>

### Moving to Kaoto

[Kaoto](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto) is a visual integration designer for Apache Camel. From version 2.15 it also runs the [Camel Language Server](https://github.com/camel-tooling/camel-language-server) for Camel routes (`*.camel.yaml`, `*.camel.xml`), Kamelets (`*.kamelet.yaml`) and `application*.properties` files: completion, validation and documentation on hover. Kaoto is also on the [Open VSX Registry](https://open-vsx.org/extension/redhat/vscode-kaoto).

1. Check that Kaoto 2.15 or later is installed. This pack installs Kaoto, so you have it unless you removed it.
2. Disable or uninstall [Language Support for Apache Camel](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-apache-camel). With Kaoto 2.15 also enabled, completion items, hovers and problems show up twice in Camel files. Its [Moving to Kaoto](https://github.com/camel-tooling/camel-lsp-client-vscode#moving-to-kaoto) section lists what Kaoto does not cover, such as Java DSL routes.

**Uninstalling this pack also uninstalls every extension listed below, Kaoto included, and the extensions of the packs among them, such as the Extension Pack for Java. This includes the ones you installed on your own.** To keep them, leave this pack installed. If you uninstall it, install the extensions you use again afterwards.

### Extension Pack

- 📦 [Language Support for Apache Camel](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-apache-camel) (deprecated: use Kaoto 2.15 or later)
- 📦 [Debug Adapter for Apache Camel](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-debug-adapter-apache-camel)
- 📦 [Kaoto](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto)
- 📦 [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
- 📦 [Spring Boot Extension Pack](https://marketplace.visualstudio.com/items?itemName=vmware.vscode-boot-dev-pack)
- 📦 [OpenShift Toolkit](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-openshift-connector)
- 📦 [Kubernetes](https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-kubernetes-tools)
- 📦 [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)
- 📦 [XML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml)
- 📦 [Tools for MicroProfile](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-microprofile)
- 📦 [Quarkus](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-quarkus)

#### Language Support for Apache Camel

<p align="left">
  <a href="https://github.com/camel-tooling/camel-lsp-client-vscode#features">Features</a> •
  <a href="https://github.com/camel-tooling/camel-lsp-client-vscode#requirements">Requirements</a> •
  <a href="https://camel-tooling.github.io/camel-lsp-client-vscode/">Documentation</a>
</p>

This is the extension that adds language support for Apache Camel for XML, Java and Yaml DSL code. It is deprecated: Kaoto 2.15 and later include its Camel Language Server features.

#### Debug Adapter for Apache Camel

<p align="left">
  <a href="https://github.com/camel-tooling/camel-dap-client-vscode#features">Features</a> •
  <a href="https://github.com/camel-tooling/camel-dap-client-vscode#requirements">Requirements</a> •
  <a href="https://camel-tooling.github.io/camel-dap-client-vscode/">Documentation</a>
</p>

This is the extension that adds Camel Debugger power by attaching to a running Camel route written in Java, Yaml or XML DSL.

#### Kaoto

<p align="left">
  <a href="https://github.com/KaotoIO/vscode-kaoto#features">Features</a> •
  <a href="https://github.com/KaotoIO/vscode-kaoto#prerequisites">Requirements</a> •
  <a href="https://github.com/KaotoIO/vscode-kaoto#limitations">Limitations</a> •
  <a href="https://kaoto.io/docs/">Documentation</a>
</p>

This extension brings an integration editor to create and deploy workflows in a visual, low-code way; with developer-friendly features like a code editor and deployments to the cloud. Kaoto augments user productivity via Apache Camel, it accelerates new users and helps experienced developers.

#### Extension Pack for Java

<p align="left">
  <a href="https://github.com/Microsoft/vscode-java-pack#extensions-included">Extensions</a> •
  <a href="https://github.com/Microsoft/vscode-java-pack#other-recommendations">Recommendations</a> •
  <a href="https://code.visualstudio.com/docs/languages/java">Documentation</a>
</p>

This extension pack is a collection of popular extensions that can help write, test and debug Java applications in Visual Studio Code.

#### Spring Boot Extension Pack

<p align="left">
  <a href="https://github.com/spring-projects/sts4/tree/main/vscode-extensions/boot-dev-pack#vs-code-spring-boot-application-development-extension-pack">Extensions</a> •
  <a href="https://github.com/spring-projects/sts4/wiki">Documentation</a>
</p>

Collection of extensions for developing and deploying Spring Boot Application.

#### OpenShift Toolkit

<p align="left">
  <a href="https://github.com/redhat-developer/vscode-openshift-tools#overview">Overview</a> •
  <a href="https://github.com/redhat-developer/vscode-openshift-tools#commands-and-features">Features</a> •
  <a href="https://github.com/redhat-developer/vscode-openshift-tools#getting-started">Getting Started</a>
</p>

The OpenShift Toolkit extends Visual Studio Code to provide all of the power and convenience of IDEs for developing cloud-native Kubernetes applications, without leaving the comfort of your IDE. For a developer to run the local code on an OpenShift instance, test & debug it and deploy it on production without worrying about the complexities around different K8s tools.

#### Kubernetes

<p align="left">
  <a href="https://github.com/vscode-kubernetes-tools/vscode-kubernetes-tools?tab=readme-ov-file#visual-studio-code-kubernetes-tools">Overview</a> •
  <a href="https://github.com/vscode-kubernetes-tools/vscode-kubernetes-tools?tab=readme-ov-file#commands-and-features">Features</a> •
  <a href="https://github.com/vscode-kubernetes-tools/vscode-kubernetes-tools?tab=readme-ov-file#getting-started-with-the-extension">Getting Started</a>
</p>

The extension for developers building applications to run in Kubernetes clusters and for DevOps staff troubleshooting Kubernetes applications.

#### YAML

<p align="left">
  <a href="https://github.com/redhat-developer/vscode-yaml#features">Features</a>
</p>

This extension provides comprehensive YAML Language support, via the [YAML language server](https://github.com/redhat-developer/yaml-language-server), with built-in Kubernetes syntax support.

#### XML

<p align="left">
  <a href="https://github.com/redhat-developer/vscode-xml#features">Features</a> •
  <a href="https://github.com/redhat-developer/vscode-xml#requirements">Requirements</a> •
  <a href="https://github.com/redhat-developer/vscode-xml/tree/main/docs#xml-documentation">Documentation</a>
</p>

This extension provides support for creating and editing XML documents, based on the [LemMinX XML Language Server](https://github.com/eclipse/lemminx).

#### Tools for MicroProfile

<p align="left">
  <a href="https://github.com/redhat-developer/vscode-microprofile#description">Features</a> •
  <a href="https://github.com/redhat-developer/vscode-microprofile#requirements">Requirements</a> •
  <a href="https://github.com/redhat-developer/vscode-microprofile/tree/master/docs">Documentation</a>
</p>

This extension provides support for the development of [MicroProfile®](https://microprofile.io/)-based applications, via the [LSP4MP project](https://github.com/eclipse/lsp4mp).

#### Quarkus

<p align="left">
  <a href="https://github.com/redhat-developer/vscode-quarkus#description">Features</a> •
  <a href="https://github.com/redhat-developer/vscode-quarkus#requirements">Requirements</a> •
  <a href="https://github.com/redhat-developer/vscode-quarkus/tree/master/docs">Documentation</a>
</p>

It provides Quarkus and MicroProfile development by extending Visual Studio Code extension for MicroProfile with Quarkus features.

### Issues

Something is not working properly? In that case, feel free to [open issues, add feature requests, report bugs, etc.](https://github.com/camel-tooling/vscode-camel-extension-pack/issues)

### Get Involved

If you'd like to help us get better, we appreciate it!
Check out our [Contribution Guide](Contributing.md) on how to do that.
