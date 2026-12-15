# Script Connector

[![](https://img.shields.io/badge/Community%20Extension-An%20open%20source%20community%20maintained%20project-FF4700)](https://github.com/camunda-community-hub/community)
[![](https://img.shields.io/badge/Lifecycle-Stable-brightgreen)](https://github.com/Camunda-Community-Hub/community/blob/main/extension-lifecycle.md#stable-)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

[![Compatible with: Camunda Platform 8](https://img.shields.io/badge/Compatible%20with-Camunda%20Platform%208-0072Ce)](https://github.com/camunda-community-hub/community/blob/main/extension-lifecycle.md#compatiblilty)

_This is a community project that provides a connector. It is not officially supported by Camunda. Everybody is invited to contribute!_
A connector to evaluate scripts (i.e. script tasks) that are not written in FEEL. Scripts are useful for prototyping, to do (simple) calculations, or creating/modifying variables.

## Usage

### Connector

The connector provides an [element template](./element-templates/script-connector.json) that can be used to configure it.

### Script languages

Available script languages are by default:
* [javascript](https://www.graalvm.org/) (GraalVM JS) [Note: Consider using the [Camunda 8 JavaScript SDK for Node.js](https://docs.camunda.io/docs/apis-tools/node-js-sdk/) if you want to run a native javascript application.]
* [groovy](http://groovy-lang.org/)
* [mustache](http://mustache.github.io/mustache.5.html)
* [kotlin](https://kotlinlang.org/)

To register new script languages, you can use the `ScriptEngineFactory` to register any JSR-223 compliant script engine.

If you want to provide a non-compliant implementation, you can use the [`ScriptEvaluatorExtension`](./connector/src/main/java/io/camunda/community/connector/script/spi/ScriptEvaluatorExtension.java) SPI.

To register custom file extensions, you can use the [`LanguageProviderExtension`](./connector/src/main/java/io/camunda/community/connector/script/spi/LanguageProviderExtension.java) SPI.

### Script context and result

Pass the variables that a script needs through the `context` input. `context` is a FEEL expression that must evaluate to a context, such as `={order: order, customer: customer}`. Each entry is bound in the script as a variable with the same name. The connector does not bind other process variables.

> [!WARNING]
> Bindings are not isolated between jobs for languages that run on a JSR-223 script engine. The connector caches one engine per language and worker thread, and adds each job's `context` entries to that engine's bindings without removing the entries of earlier jobs. Global variables that a script sets can also stay in the bindings. A script can therefore see a variable from an earlier job on the same thread, even when the current `context` does not include it. Always pass every variable that a script reads, and don't rely on a variable being absent.

The script result is the value of its last expression. Use the `resultVariable` or `resultExpression` field of the element template to write it to the process. Groovy maps and lists, and JavaScript objects and arrays, become JSON objects and arrays.

### Inline scripts

Set **Type** to `Embedded` to keep the script in the BPMN model. The script can span several lines. The following Groovy script calculates an order total and a discount from two context variables:

```groovy
def subtotal = order.items.sum { it.price * it.quantity }
def discount = customer.vip ? 0.1 : 0

[
  subtotal: subtotal,
  discount: discount,
  total   : subtotal * (1 - discount)
]
```

In the BPMN XML, the Camunda Modeler stores this script as the `script.embedded` input. XML attribute values can't contain raw line breaks, so they are encoded as `&#10;`. Keep this encoding if you edit the XML by hand. Otherwise, the XML parser replaces the line breaks with spaces, and a script that depends on them, for example one with `//` comments, no longer works.

```xml
<bpmn:serviceTask id="calculateTotal" name="Calculate total"
    zeebe:modelerTemplate="io.camunda.community:script-connector" zeebe:modelerTemplateVersion="1">
  <bpmn:extensionElements>
    <zeebe:taskDefinition type="io.camunda.community:script-connector:1" />
    <zeebe:ioMapping>
      <zeebe:input source="embedded" target="script.type" />
      <zeebe:input source="groovy" target="script.language" />
      <zeebe:input source="def subtotal = order.items.sum { it.price * it.quantity }&#10;def discount = customer.vip ? 0.1 : 0&#10;&#10;[&#10;  subtotal: subtotal,&#10;  discount: discount,&#10;  total   : subtotal * (1 - discount)&#10;]" target="script.embedded" />
      <zeebe:input source="={order: order, customer: customer}" target="context" />
    </zeebe:ioMapping>
    <zeebe:taskHeaders>
      <zeebe:header key="elementTemplateVersion" value="1" />
      <zeebe:header key="elementTemplateId" value="io.camunda.community:script-connector" />
      <zeebe:header key="resultVariable" value="pricing" />
    </zeebe:taskHeaders>
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

`script.embedded` supports FEEL. A value that starts with `=` is evaluated as a FEEL expression first, and the connector runs the resulting string as the script.

Inline scripts work well for short calculations. Store a script as a resource instead if it is long, is reused by several processes, or needs tests and code review.

### Script resources

Set **Type** to `Resource` to load the script when the job runs. The connector derives the script language from the file extension, for example `.groovy`, `.js`, `.kt`, or `.mustache`. See [`script-resource-extensions.properties`](./connector/src/main/resources/script-resource-extensions.properties) for all extensions.

| `script.resource` | Loads the script from |
| --- | --- |
| `classpath:scripts/calculate-total.groovy` | The class path of the connector runtime. The path is relative to the class path root and must not start with `/`. |
| `file:/opt/scripts/calculate-total.groovy` | The file system of the connector runtime. |
| `https://example.com/scripts/calculate-total.groovy` | Any other value is opened as a URL. The URL must end with the file extension, so a query string such as `?v=2` prevents the connector from detecting the language. |

The connector loads the script from the runtime that executes the job, not from the engine or the Modeler. Make sure that the file or class path resource is available in every runtime that runs the connector.

```xml
<bpmn:serviceTask id="calculateTotal" name="Calculate total"
    zeebe:modelerTemplate="io.camunda.community:script-connector" zeebe:modelerTemplateVersion="1">
  <bpmn:extensionElements>
    <zeebe:taskDefinition type="io.camunda.community:script-connector:1" />
    <zeebe:ioMapping>
      <zeebe:input source="resource" target="script.type" />
      <zeebe:input source="classpath:scripts/calculate-total.groovy" target="script.resource" />
      <zeebe:input source="={order: order, customer: customer}" target="context" />
    </zeebe:ioMapping>
    <zeebe:taskHeaders>
      <zeebe:header key="elementTemplateVersion" value="1" />
      <zeebe:header key="elementTemplateId" value="io.camunda.community:script-connector" />
      <zeebe:header key="resultVariable" value="pricing" />
    </zeebe:taskHeaders>
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

`classpath:` resources are most useful if you [include the connector in your process application](#as-a-dependency-of-your-process-application). You can then version and test the scripts with your application code, for example in `src/main/resources/scripts/calculate-total.groovy`. To use `classpath:` with the standalone or bundled runtime, add the scripts to the class path of that runtime. For example, put a JAR with your scripts on the bundled runtime's `loader.path`.

### Legacy

>The legacy implementation is still in place to support older implementations. Please use the new connector!

The legacy connector provides compatibility with the previous implementation `zeebe-script-worker`.

>The context does not offer access to `job` or `zeebeClient` anymore.

Example BPMN with service task:

```xml
<bpmn:serviceTask id="scripting" name="Evaluate the Script">
  <bpmn:extensionElements>
    <zeebe:taskDefinition type="script" />
    <zeebe:taskHeaders>
      <zeebe:header key="language" value="javascript" />
      <zeebe:header key="script" value="a + b" />
      <zeebe:header key="resultVariable" value="result" />
    </zeebe:taskHeaders>
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

* the worker is registered for the type `script`
* required custom headers:
  * `language` - the name of the script language
  * `script` - the script to evaluate
  * `resultVariable` - the result of the evaluation is passed to this variable

## Install

### Docker

For a local setup, the repository contains a [docker-compose file](docker/docker-compose.yml). It starts a Zeebe broker and both (standalone and bundled) containers.

```
mvn clean package
cd docker
docker-compose up
```

#### Standalone Runtime

The docker image for the connector runtime is published as GitHub package.

```
docker pull ghcr.io/camunda-community-hub/script-connector/runtime:latest
```

Configure the connection to the Zeebe broker by following the [official documentation of the camunda spring boot starter](https://docs.camunda.io/docs/apis-tools/camunda-spring-boot-starter/getting-started/).

The docker-compose file shows an example how this works.

#### Bundled Runtime

To run the connector inside the bundle, you can use the shaded jar.

The docker-compose file shows an example how this works.

### Manual

#### Standalone Runtime

1. Download the runtime jar `script-connector-runtime-{VERSION}.jar`
2. Start the connector runtime `java -jar script-connector-runtime-{VERSION}.jar`

#### Bundled Runtime

1. Download the shaded connector jar  `script-connector-{VERSION}-shaded.jar`
2. Copy it to your connector runtime.

### As a dependency of your process application

You don't need a separate runtime to run the connector. Instead, you can include it as a JAR in a Spring Boot process application, for example the application that contains your job workers. Use this setup to keep the scripts on the application's class path and deploy them with the application.

1. Add the connector and the Camunda connector runtime to your `pom.xml`. Use the version of `spring-boot-starter-camunda-connectors` that matches your Camunda version.

   ```xml
   <dependency>
     <groupId>io.camunda.connectors.community</groupId>
     <artifactId>script-connector</artifactId>
     <version>${version.script-connector}</version>
   </dependency>
   <dependency>
     <groupId>io.camunda.connector</groupId>
     <artifactId>spring-boot-starter-camunda-connectors</artifactId>
     <version>${version.camunda-connectors}</version>
   </dependency>
   ```

   Use the regular `script-connector` JAR, not the `-shaded` JAR. Maven then manages the script engine dependencies (GraalJS, Groovy, Kotlin, and JMustache) with the rest of your application.

2. Configure the connection to the cluster as described in the [Camunda Spring Boot Starter documentation](https://docs.camunda.io/docs/apis-tools/camunda-spring-boot-starter/getting-started/). The connector runtime finds the Script Connector through its `META-INF/services` registration and starts a job worker for the type `io.camunda.community:script-connector:1`. You don't need to write extra code.

   If your application only runs outbound connectors, you can turn off the inbound features:

   ```yaml
   camunda:
     connector:
       polling:
         enabled: false
       webhook:
         enabled: false
   ```

3. Add your scripts to `src/main/resources`, for example `src/main/resources/scripts/calculate-total.groovy`. Reference them in the model as `classpath:scripts/calculate-total.groovy`.

4. If you use Kotlin scripts and package your application with the `spring-boot-maven-plugin`, configure the plugin to unpack `kotlin-compiler-embeddable`. The Kotlin script engine can't run from inside a nested JAR. See [`runtime/pom.xml`](./runtime/pom.xml) for an example.

   ```xml
   <plugin>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-maven-plugin</artifactId>
     <configuration>
       <requiresUnpack>
         <dependency>
           <groupId>org.jetbrains.kotlin</groupId>
           <artifactId>kotlin-compiler-embeddable</artifactId>
         </dependency>
       </requiresUnpack>
     </configuration>
   </plugin>
   ```

The connector runtime in your application activates a job worker for each job type. Don't run the standalone runtime or the bundled runtime for the same job type at the same time. Otherwise, jobs are distributed between the runtimes, and a job can fail in a runtime that doesn't have your `classpath:` scripts.

## Code of Conduct

This project adheres to the Contributor Covenant [Code of
Conduct](/CODE_OF_CONDUCT.md). By participating, you are expected to uphold
this code. Please report unacceptable behavior to code-of-conduct@zeebe.io.
