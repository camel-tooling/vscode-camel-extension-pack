# Change Log

## 0.0.20

* Deprecate the extension pack in favor of [Kaoto](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto), which includes the Camel Language Server features of Language Support for Apache Camel from version 2.15

## 0.0.19

* Remove VS Code Tooling for Apache Camel K:
    * Deploy of standalone files have been migrated to VS Code Debug adapter. It now relies on Camel JBang Kubernetes instead of Camel K.
    * Java standalone support has not been migrated yet but it can be manually configured using VS Code JBang (not included in the extension pack). See [Camel documentation](https://camel.apache.org/manual/camel-jbang.html#_editing_code_using_vscode_or_idea_editors).
* Add VS Code Yaml and Kubernetes extensions which were previously pulled by VS Code Camel K

## 0.0.18

* Update id for the Spring Boot extension pack

## 0.0.17

* Remove deprecated AtlasMap extension

## 0.0.16

* Remove deprecated Project Initializer extension

## 0.0.15

* Add [Kaoto](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto) extension
* Mention deprecation of Project Initializer

## 0.0.14

* Adds [Tools for Microprofile](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-microprofile) and [Quarkus tools for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-quarkus) extensions.

## 0.0.13

* Remove no more maintained Didact extension

## 0.0.12

* Add [Debug adapter for Apache Camel](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-debug-adapter-apache-camel) extension

## 0.0.11

* Remove wsdl as keyword of the extension
* Add keyword to help discovery with Camel yaml dsl

## 0.0.10

* Remove VS Code wsdl2rest as this extension is now deprecated

## 0.0.8

* Setup Jenkins CI to publish on https://open-vsx.org/ too on each release.

## 0.0.7

* Add [Didact tutorial](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-didact)

## 0.0.6

* Add [Tooling for Apache Camel K](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-camelk)
* Add [AtlasMap Data Transformation editor](https://marketplace.visualstudio.com/items?itemName=redhat.atlasmap-viewer)

## 0.0.5

* Fix wsdl2rest extension reference
* Include XML language support

## 0.0.4

* Update naming approved by Red Hat legal

## 0.0.3

* Improve description in the Readme
* Move publisher to Red Hat to gain visibility

## 0.0.2

* Add [WSDL 2 Camel REST DSL](https://marketplace.visualstudio.com/items?itemName=camel-tooling.vscode-wsdl2rest)

## 0.0.1

* Initial release with:
  * [Language Support for Apache Camel](https://marketplace.visualstudio.com/items?itemName=camel-tooling.vscode-apache-camel)
  * [OpenShift Connector](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-openshift-connector)
  * [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
  * [SpringBoot extension pack](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-boot-dev-pack)
  * [Project initializer by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.project-initializer)  
