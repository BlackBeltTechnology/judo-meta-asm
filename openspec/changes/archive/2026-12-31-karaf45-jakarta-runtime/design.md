## Context

Part of feature: **karaf45-jakarta-runtime**

## Upstream Changes

## Upstream Module Changes

### cxf-jaxrs-application-manager

**API Surface:**

- `src/main/java/hu/blackbelt/jaxrs/CxfServerManager.java: public void startApplication(final Long applicationId, final Application application, final Bundle registeringBundle, final List<Object> providers)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: public class BundleDelegatingClassLoader extends ClassLoader`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: public Bundle getBundle()`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public void bundleChanged(BundleEvent event)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public Object load(ClassLoader cl, Bus b)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public Extension cloneNoObject()`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public class CxfOsgiActivator implements BundleActivator`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public void start(BundleContext context)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public void stop(BundleContext context)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public void removedService(ServiceReference<HttpService> reference, HttpService service)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public void modifiedService(ServiceReference<HttpService> reference, HttpService service)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public HttpService addingService(ServiceReference<HttpService> reference)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/ServletExporter.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/ServletExporter.java: public void updated(Dictionary properties) throws ConfigurationException`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public class CxfServerManagerTest`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void setUp() throws Exception`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Bus getBus()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void tearDown()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void usesBundleThatRegisteredTheApplication()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void usesBundleOfApplicationClassWhenServiceIsAlreadyUnregistered()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void keepsBundleOnRestart()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Map<String, Object> getProperties()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public String get()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Bundle getBundle()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`


**Files changed:** 27

- `AGENTS.md`

- `CHANGELOG.md`

- `README.md`

- `examples/echo/Echo.java`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/application-management/spec.md`

- `.../specs/cxf-server/spec.md`

- `.../specs/providers/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `.../hu/blackbelt/jaxrs/ApplicationManager.java`

- `.../java/hu/blackbelt/jaxrs/ApplicationStore.java`

- `.../java/hu/blackbelt/jaxrs/CxfServerManager.java`

- `.../java/hu/blackbelt/jaxrs/ServerManager.java`

- `.../hu/blackbelt/jaxrs/SharedProviderStore.java`

- `.../jaxrs/application/BasicApplication.java`

- `.../jaxrs/osgi/BundleDelegatingClassLoader.java`


### karaf-features


**Files changed:** 20

- `AGENTS.md`

- `karaf-features-apache-arrow/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-common/pom.xml`

- `karaf-features-common/src/main/feature/feature.xml`

- `karaf-features-eclipse-emf/pom.xml`

- `karaf-features-google/pom.xml`

- `karaf-features-google/src/main/feature/feature.xml`

- `karaf-features-jackson/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-jasperreports/pom.xml`

- `karaf-features-jxls/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-xdocreport/pom.xml`

- `.../src/main/feature/feature.xml`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### mapper


**Files changed:** 10

- `AGENTS.md`

- `README.md`

- `.../blackbelt/mapper/itest/CoercerServiceTest.java`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/features/spec.md`

- `.../specs/mapper-itest/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### openapi-generator-cxf-jaxrs-client-osgi-ds

**API Surface:**

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public class JakartaOutputTest`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public static final TemporaryFolder OUTPUT = new TemporaryFolder()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public static void generate()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedFilesDoNotUseOldApis()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedCodeUsesJakarta()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedPomTargetsCxf4()`


**Files changed:** 17

- `AGENTS.md`

- `README.md`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/codegen/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `.../codegen/JavaCXFClientOsgiDsCodegen.java`

- `.../resources/JavaJaxRS/cxf/osgi/ds/api.mustache`

- `.../JavaJaxRS/cxf/osgi/ds/api_test.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/model.mustache`

- `.../cxf/osgi/ds/modelServiceActivator.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/pojo.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/pom.mustache`

- `.../hu/blackbelt/openapi/JakartaOutputTest.java`


### osgi-asciidoc-converter


**Files changed:** 8

- `AGENTS.md`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/itest/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### osgi-configuration-mapper

**API Surface:**

- `src/test/java/hu/blackbelt/configuration/mapper/DefaultTemplatedConfigSetTest.java: public void init() throws IOException, InvalidSyntaxException, InterruptedException`


**Files changed:** 12

- `AGENTS.md`

- `CONTRIBUTING.md`

- `README.md`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/configuration-mapper/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `src/main/bindings/SkipElementProperties.xjc`

- `.../OsgiTemplatedConfigurationSetHandler.java`

- `.../mapper/DefaultTemplatedConfigSetTest.java`


### java-embedded-compiler


**Files changed:** 22

- `AGENTS.md`

- `CONTRIBUTING.md`

- `README.md`

- `java-embedded-compiler-ecj/pom.xml`

- `.../compiler/ecj/EclipseCompilerUtilTest.java`

- `.../rest/northwind/services/CategoryInfo.java`

- `.../rest/northwind/services/CategoryInfo.java`

- `.../src/test/resources/jakarta.ws.rs-api-4.0.0.jar`

- `.../src/test/resources/javax.ws.rs-api-2.1.1.jar`

- `java-embedded-compiler-jdt/pom.xml`

- `.../api/filemanager/JdtCompilerUtilTest.java`

- `.../rest/northwind/services/CategoryInfo.java`

- `.../rest/northwind/services/CategoryInfo.java`

- `.../src/test/resources/jakarta.ws.rs-api-4.0.0.jar`

- `.../src/test/resources/javax.ws.rs-api-2.1.1.jar`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/integration-tests/spec.md`


### osgi-email


**Files changed:** 14

- `AGENTS.md`

- `README.md`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/integration-tests/spec.md`

- `.../specs/karaf-features/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `osgi-email-itest/pom.xml`

- `.../src/test/resources/test-features.xml`

- `osgi-email-karaf-features/pom.xml`

- `.../src/main/feature/feature.xml`

- `pom.xml`


### judo-meta-jql


**Files changed:** 8

- `AGENTS.md`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/osgi-itest/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `osgi-itest/src/test/resources/test-features.xml`

- `pom.xml`


### judo-meta-jsl


**Files changed:** 7

- `AGENTS.md`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `osgi-itest/src/test/resources/test-features.xml`

- `pom.xml`


### judo-zeta


**Files changed:** 12

- `AGENTS.md`

- `README.md`

- `docs/validation/architecture/overview.md`

- `docs/validation/reference/troubleshooting.md`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `.../java/hu/blackbelt/judo/zeta/itest/AGENTS.md`

- `osgi-itest/src/test/resources/AGENTS.md`

- `osgi-itest/src/test/resources/test-features.xml`

- `pom.xml`


### osgi-filestore

**API Surface:**

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: @Override`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: public String getCharacterEncoding()`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: @Override`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: public String getContentType()`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: @Override`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: public int getContentLength()`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: @Override`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: public long contentLength()`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: @Override`

- `filestore-servlet/src/main/java/hu/blackbelt/osgi/filestore/servlet/JakartaUploadContext.java: public InputStream getInputStream() throws IOException`

- `filestore-servlet/src/test/java/hu/blackbelt/osgi/filestore/servlet/MultipartLimitsTest.java: @Override`

- `filestore-servlet/src/test/java/hu/blackbelt/osgi/filestore/servlet/MultipartLimitsTest.java: public boolean isFinished()`

- `filestore-servlet/src/test/java/hu/blackbelt/osgi/filestore/servlet/MultipartLimitsTest.java: @Override`

- `filestore-servlet/src/test/java/hu/blackbelt/osgi/filestore/servlet/MultipartLimitsTest.java: public boolean isReady()`

- `filestore-servlet/src/test/java/hu/blackbelt/osgi/filestore/servlet/MultipartLimitsTest.java: @Override`

- `filestore-servlet/src/test/java/hu/blackbelt/osgi/filestore/servlet/MultipartLimitsTest.java: public void setReadListener(final ReadListener listener)`


**Files changed:** 25

- `AGENTS.md`

- `filestore-itest/pom.xml`

- `.../osgi/filestore/itest/FilestoreTest.java`

- `filestore-servlet/pom.xml`

- `.../hu/blackbelt/osgi/filestore/servlet/AGENTS.md`

- `.../filestore/servlet/AbstractUploadListener.java`

- `.../osgi/filestore/servlet/DownloadServlet.java`

- `.../filestore/servlet/JakartaUploadContext.java`

- `.../osgi/filestore/servlet/UploadAction.java`

- `.../osgi/filestore/servlet/UploadListener.java`

- `.../osgi/filestore/servlet/UploadServlet.java`

- `.../osgi/filestore/servlet/UploadUtils.java`

- `.../filestore/servlet/utils/CorsProcessor.java`

- `.../osgi/filestore/servlet/BlankTokenTest.java`

- `.../filestore/servlet/MultipartLimitsTest.java`

- `.../servlet/ServletConfigurationWarningTest.java`

- `.../osgi/filestore/servlet/WithoutOsgiTest.java`

- `.../filestore/servlet/utils/CorsProcessorTest.java`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`



## Module: judo-meta-asm

### Module Architecture (from AGENTS.md)

# judo-meta-asm

Supplies the JUDO platform's ASM (Abstract Syntax Model) layer. The metamodel is plain
Ecore — `model/model/Ecore.ecore` is the EMF Ecore metamodel itself (`nsURI`
`http://www.eclipse.org/emf/2002/Ecore`), and no EMF implementation classes are generated
from it — so everything JUDO-specific lives in the runtime around it: `AsmModel` owns the
load/save/validate lifecycle, `AsmUtils` + `AsmUtilsCache` resolve fully-qualified names and
read the extended-metadata `EAnnotation`s that carry all ASM semantics, `AsmEpsilonValidator`
drives EVL constraint scripts, and generated fluent builders let callers construct models in
code. The same runtime ships three ways: as an Eclipse plugin/feature/P2 site (Tycho), as a
standalone OSGi bundle that publishes `AsmModel` services out of model-carrying bundles, and
as a `judo-cli-api` `ModelValidator` / `FqnResolver` provider for the CLI.

**Repository:** BlackBeltTechnology/judo-meta-asm
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21
**Build System:** Maven 3.9.4+ with Tycho 4.0.13 (Eclipse plugin builds) and Maven Wrapper (`./mvnw`)
**Version:** `1.1.4-SNAPSHOT`, CI-friendly via `${revision}` + flatten-maven-plugin

## Reactor map

Root `pom.xml` has `pom` packaging and declares its six modules inside the `modules` profile,
which is active unless `-DskipModules=true` is passed. `targetdefinition/` is NOT a reactor
module — it is the Tycho target platform working directory.

<modules>

| Module | Packaging | What it is for |
|---|---|---|
| `model` | `eclipse-plugin` (`hu.blackbelt.judo.meta.asm.model`) | The only code-producing module. Carries `Ecore.ecore` (the metamodel the whole platform types against), the hand-written runtime (`runtime/`, `support/`), the CLI SPI implementations (`cli/`), the Java validator (`validation/`), the EMF resource-factory overrides (`org/eclipse/emf/ecore/util/`), the EVL scripts, and the MWE2 workflow that regenerates `src-gen/`. Tycho cannot compile Lombok, so sources are delomboked before the plugin is built; `MANIFEST.MF` (bundle `hu.blackbelt.judo.meta.asm.model`, activator `hu.blackbelt.judo.eclipse.asm.Activator`) is the authority on what this plugin exports, not the POM. |
| `model-test` | `jar` (test only) | Executable specification of that runtime — FQN resolution, builder API, EAnnotation handling, inheritance resolution, and EVL-vs-Java validation parity. Held out of `model` so the Tycho-built plugin ships no test code; it depends on `model` as an ordinary Maven artifact, which is why it also runs under `-Dtycho.mode=maven`. |
| `osgi` | `bundle` (Felix maven-bundle-plugin 5.1.8) | Republishes the `model` packages as a plain OSGi bundle for non-Eclipse containers and adds `AsmModelBundleTracker`. Its `Include-Resource` copies `../model/model` to `meta/asm` and `../model/src/main/epsilon/validations` to `validations` — that copy is what makes `AsmEpsilonValidator.calculateAsmValidationScriptURI()` resolve under a `jar:bundle:` URI. `hu.blackbelt.judo.cli.api` is deliberately excluded from `Import-Package`, so the CLI SPI classes are dead weight inside OSGi rather than an unresolvable wire. |
| `osgi-itest` | `jar` (test only) | Proves the `osgi` bundle actually resolves and registers `AsmModel` services inside a real container (Pax Exam 4.13.5 driving Apache Karaf 4.4.7). Catches wiring faults — a missing `Import-Package`, a resource that did not get embedded — that no unit test can see. Needs a provisionable Maven repository, so it is the module that fails first offline. |
| `feature` | `eclipse-feature` (packaging-only) | Eclipse feature `hu.blackbelt.judo.meta.asm.feature` — the installable grouping that lets Eclipse users pull the plugin in via "Install New Software". Holds `feature.xml`, `p2.inf` and the EPL-2.0 text only; no sources, so no `AGENTS.md`. |
| `site` | `eclipse-repository` (packaging-only) | Builds the P2 update site from `category.xml`, exposing categories `asm` (the feature) and `asm_source` (`…feature.source`, produced by tycho-source-plugin). Consumed by Eclipse, never by Maven callers; no sources, so no `AGENTS.md`. |

</modules>

## Directory Structure

```
judo-meta-asm/
├── model/                  # Core Eclipse plugin: Ecore metamodel, hand-written Java, generated code, EVL validation
│   ├── model/              # Ecore model definitions (Ecore.ecore, Ecore.genmodel, Ecore.aird)
│   ├── src/main/java/      # Hand-written Java sources (runtime, support, CLI SPI, validation)
│   │   ├── hu/blackbelt/judo/meta/asm/runtime/    # AsmModel, AsmUtils, AsmEpsilonValidator, AsmUtilsCache
│   │   ├── hu/blackbelt/judo/meta/asm/support/    # AsmModelResourceSupport
│   │   ├── hu/blackbelt/judo/meta/asm/cli/        # AsmValidatorImpl, AsmFqnResolverImpl
│   │   ├── hu/blackbelt/judo/meta/asm/validation/ # AsmValidator, AsmModelProvider
│   │   ├── hu/blackbelt/judo/eclipse/asm/         # Activator (Eclipse plugin lifecycle)
│   │   └── org/eclipse/emf/ecore/util/            # Ecore resource factory / resource overrides
│   ├── src/main/epsilon/   # Epsilon EVL validation rules
│   ├── src/workflow/       # MWE2 code generation workflow
│   ├── src-gen/            # Generated builders, helpers, runtime model (DO NOT EDIT)
│   └── META-INF/           # Eclipse plugin manifest
├── model-test/             # JUnit 5 unit tests for model utilities and validation
├── osgi/                   # OSGi bundle wrapper (Maven Bundle Plugin)
├── osgi-itest/             # OSGi integration tests (Karaf + Pax Exam)
├── feature/                # Eclipse feature definition
├── site/                   # Eclipse P2 update site
├── targetdefinition/       # Tycho target platform working directory (not a reactor module)
├── .github/workflows/      # GitHub Actions CI/CD pipeline
├── docs/                   # Validation documentation
├── openspec/               # OpenSpec capability specifications
├── logback-test.xml        # Test logging configuration
└── pom.xml                 # Parent POM
```

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the per-file
record for the files in that directory. This module-root `AGENTS.md` holds doctrine, the
module purpose, the reactor map, and build/operational instruction only — never a per-file
index.

**Keep the root lean.** This file loads into every agent turn — every byte costs tokens on
every turn. A verbose root buries the rules the model must follow (signal dilution) and
measurably degrades adherence. Default assumption: your update does NOT belong here — route
it by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/<topic>.md` |
| End-user / developer setup | `README.md` / `CONTRIBUTING.md` |
| Cross-cutting rule every agent needs every turn (rare) | this file |

**Row quality bar.** A row must not be reconstructible from the file's basename alone. Open
the file, then write purpose + named exports + the contract a caller can violate. Caveman
style: present tense, subject-verb-object, articles dropped, identifiers verbatim.

**Read before editing (chain walk).** Before editing a file, read the nearest `AGENTS.md`
chain root→leaf so you know the file's recorded purpose, contracts, and change history. Do
not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row in the
nearest directory `AGENTS.md`: find the row, update its purpose in place; if absent, add it
in path-alphabetical order. New source-bearing directory → scaffold its `AGENTS.md`. One row
per file. Packaging-only maven directories appear in the reactor map above and get no file.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi auto-injects a
directory `AGENTS.md` on every turn when cwd sits at/below it, so an over-large directory
`AGENTS.md` is not supported. A row exceeding ~400 characters of detail promotes to a
per-file `<File>.AGENTS.md` sidecar beside it; the directory `AGENTS.md` keeps a one-line
summary plus a `→ see \`<File>.AGENTS.md\`` pointer. The sidecar is pull-only (pi never
auto-injects it) yet stays search-indexed. Do not inflate a row to justify a sidecar.

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line purpose + key
exports per file, not raw bytes. **This fires on the ACTION, not the intent** — before you
`grep`/`rg` for a symbol, `cat`/read a file to learn what it does, or chase an import, the kb
call goes first. It fires **even mid-task when you already know the file**.

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" model/src` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` |
| `grep -rn "feature\|topic" model/src` — how does X work | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through:** if the kb call returns nothing relevant, `rg` / source read is allowed —
then add the missing directory `AGENTS.md` row per the WRITE discipline above.

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Discipline Skills

During implementation, invoke the matching `eng-disciplines` skill when a task
signal appears. Skills auto-trigger on natural language, but the implement loop
may never utter the phrase — this table makes the mapping explicit (signals are
observable in the diff / `tasks.md`, not vague intent):

| Task signal (in diff / tasks.md) | Skill |
|---|---|
| touches auth, untrusted input, secrets, webhooks, PII | `security-hardening` |
| spec has a latency/throughput budget, or a large-data / high-traffic path | `performance-optimization` |
| new endpoint, job, external call, or "can't tell what happened in prod" | `observability-instrumentation` |
| non-trivial/irreversible step (migration, public API, cross-boundary) BEFORE it stands | `doubt-driven-review` |
| a bug surfaces mid-implementation | `systematic-debugging` |
| runtime state opaque, `console.log` insufficient | `node-inspect-debugger` |
| feature works + tests pass but the implementation feels heavy | `code-simplification` |

The end gates (`code-review`, `code-quality`) remain unchanged and run at completion before commit.

## Build Commands

```bash
# Full build (all modules)
./mvnw clean install

# Run unit tests only
./mvnw clean test -pl model-test

# Run a single test class
./mvnw test -pl model-test -Dtest=AsmUtilsTest

# Run a single test method
./mvnw test -pl model-test -Dtest=AsmUtilsTest#testGetFQN

# Skip Tycho overhead for faster local builds
./mvnw clean install -Dtycho.mode=maven

# Regenerate code from Ecore model
./mvnw generate-sources -pl model
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Activates all submodules (enabled by default; disable with `-DskipModules=true`) |
| `sign-artifacts` | GPG-signs built artifacts using simplify4u sign-maven-plugin |
| `release-dummy` | Deploys to local `/tmp/` directory for testing |
| `release-judong` | Deploys to JUDO Nexus repository (`nexus.judo.technology`) |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH |
| `generate-github-asciidoc-diagrams` | Renders AsciiDoc diagrams to PNG using asciidoctor-maven-plugin |
| `update-source-code-license` | Updates EPL-2.0 license headers in source files |

## Build Inputs Outside Any Source Directory

These files govern the build but live in directories that carry no `AGENTS.md`; their
behaviour is recorded here.

- **`pom.xml`** (root) — parent POM. Pins every dependency version, the `${revision}` version
  scheme, Tycho/Lombok/JaCoCo/Sonar plugin management, and all deploy profiles. The reactor
  module list lives inside the `modules` profile, not at top level, so `-DskipModules=true`
  builds the parent alone.
- **`model/model/Ecore.ecore`** — the metamodel every generator and every JUDO consumer types
  against. It is the EMF Ecore metamodel verbatim (`nsURI`
  `http://www.eclipse.org/emf/2002/Ecore`), which is why `AsmModelResourceSupport` registers
  only `EcorePackage.eINSTANCE` and no ASM-specific package. `Ecore.genmodel` and `Ecore.aird`
  accompany it for EMF/Sirius tooling; the standard `EcoreGenerator` step is disabled in the
  MWE2 workflow, so editing the genmodel alone changes nothing.
- **`model/META-INF/MANIFEST.MF`** — Eclipse bundle descriptor for
  `hu.blackbelt.judo.meta.asm.model`, `singleton:=true`, version `1.1.4.qualifier`, execution
  environment `JavaSE-21`, activator `hu.blackbelt.judo.eclipse.asm.Activator`. Exports
  `…asm.runtime`, `…asm.support`, `org.eclipse.emf.ecore.runtime/.support/.util/.util.builder`
  — a new public package is invisible to Eclipse consumers until it is added here.
  `Require-Bundle` re-exports `org.eclipse.emf.ecore` and `…ecore.xmi`, so dependents inherit
  EMF transitively. `Bundle-ActivationPolicy: lazy`.
- **`logback-test.xml`** (root) — test-only logging: single `CONSOLE` appender at `info`, plus
  a `LevelChangePropagator` with `resetJUL` so `java.util.logging` output from EMF/Epsilon is
  routed into SLF4J instead of bypassing it. Raising a test's log expectations means changing
  this file, not the test.
- **`.github/workflows/build.yml`** — CI pipeline: version calculation, build, deploy,
  release. Sibling workflows cover version bumps, tagged releases, PR labelling, and draft
  cleanup.

## Technology Stack

### Core Technologies
- **Eclipse EMF Ecore** — metamodel foundation
- **Tycho 4.0.13** — Eclipse plugin/feature/site build integration with Maven
- **Epsilon Runtime** — EVL (Epsilon Validation Language) validation engine; `model` declares `epsilon-runtime-execution` `provided` (optional, only `AsmEpsilonValidator` needs it; callers declare Epsilon themselves, not transitive). See change: split-etl-artifacts.
- **Lombok 1.18.48** — boilerplate reduction (delomboked for Eclipse/Tycho compatibility)
- **Xtext 2.39.0 / MWE2** — code generation workflow for builders and helpers
- **judo-cli-api** — CLI integration SPI (ModelValidator, FqnResolver)
- **Guava** — `LoadingCache` backing `AsmUtilsCache`

### Build & Quality
- **Maven 3.9.4+** with Maven Wrapper (`./mvnw`)
- **JUnit 5.9.1** with **Hamcrest 2.2** matchers for unit testing
- **Pax Exam 4.13.5** with **Apache Karaf 4.4.7** for OSGi integration testing
- **JaCoCo 0.8.16** — code coverage
- **SonarQube** — static analysis (via sonar-maven-plugin 3.9.1)
- **flatten-maven-plugin** — CI-friendly version resolution (`${revision}`)

## Code Generation Pipeline

The MWE2 workflow (`model/src/workflow/generateModel.mwe2`) generates code into `model/src-gen/`:

1. **DirectoryCleaner** — wipes `src-gen/` to remove stale artifacts
2. **HelperGeneratorWorkflow** — generates utility methods for Ecore model elements
3. **BuilderGeneratorWorkflow** — generates fluent builder API classes (e.g., `EPackageBuilder`, `EClassBuilder`, `EAttributeBuilder`)
4. **RuntimeModelGeneratorWorkflow** — generates JUDO-specific runtime model wrapper with name/version resolution

Input: `model/model/Ecore.ecore`. Triggered via `exec-maven-plugin` in the `generate-sources` phase.

**Never hand-edit files in `model/src-gen/`** — they are regenerated.

## Extended Metadata Pattern

ASM-specific metadata is stored in Ecore's `EAnnotation` mechanism under the namespace
`http://blackbelt.hu/judo/meta/ExtendedMetadata`. Key operations in `AsmUtils`:
- `getExtensionAnnotationValue()` — read annotation value
- `addExtensionAnnotation()` — create/update annotation
- `annotatedAsTrue()` / `annotatedAsFalse()` — boolean annotation checks
- `getExtensionAnnotationListByName()` — find all annotations by name

## Development Environment

**Required:**
- Java 21 JDK
- Maven 3.9.4+ (or use included `./mvnw` wrapper)

**Recommended:**
- Eclipse IDE with m2e, Epsilon, and Modeling Tools plugins (for Ecore editing and MWE2 workflow execution)
- VSCode or Zed with Java extensions (settings files included in `.vscode/` and `.zed/`)

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** `1.1.4-SNAPSHOT` (CI-friendly via `${revision}` property and flatten-maven-plugin)
- **Branch Naming:** GitFlow-based — `feature/JNG-xxx_description`, `bugfix/JNG-xxx_description`, `release/x.y.z`
- **Commit Rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **CI Versions:** Development builds use `major.minor.qualifier.timestamp_commitHash_branchName` format

## Important Notes

1. **Never hand-edit files in `model/src-gen/`** — they are regenerated from the Ecore model via the MWE2 workflow
2. Extended metadata is stored in EAnnotations under `http://blackbelt.hu/judo/meta/ExtendedMetadata`
3. Tycho does not support Lombok directly; all Eclipse plugin sources use delomboked code
4. Maven and Eclipse use different version conventions (`-SNAPSHOT` vs `.qualifier`); Tycho Versions Plugin handles the translation
5. The `model/` module uses `eclipse-plugin` packaging — standard Maven lifecycle phases may behave differently under Tycho
6. OSGi integration tests require a Karaf container and may need network access for provisioning
7. Test models are constructed programmatically using the generated builder API (see `EmfBuilderTest`)
8. `AsmUtils` (~1,765 lines) is the largest and most important utility — FQN resolution, type classification, annotation access, and stream-based model queries all funnel through it

## Related Documentation

- [README](README.md) — project introduction, module overview, architecture diagrams
- [CONTRIBUTING](CONTRIBUTING.md) — development setup, code structure, troubleshooting, submission guidelines
- [CI Flow](.github/CIFLOW.md) — branch strategy, version numbers, GitHub Actions workflows


## Design

## Context

The largest and riskiest step of the Java 25 work. It is done on Java 21, so that it can be released and used on its own.

## Goals / Non-Goals

**Goals:** the same application behaviour on Karaf 4.5, proven by the same tests.
**Non-Goals:** supporting `javax` and `jakarta` applications in one container.

## Decisions

**D1 One coordinated branch.** All modules move on one feature branch in rank order. Merging half of it would leave `develop` without a working platform. Pull requests merge upstream first, in one session.

**D2 Mechanical conversion first.** One commit per module contains only the scripted package change. Manual fixes follow in separate commits, so that reviewers can skip the first one. The script is `convert-jakarta.py`. Run on all 39 modules on 2026-12-30 it left two places for a manual change, and a second run changed nothing. It also removes the CXF features from `test-features.xml`: the tests of the model modules install them without need, and do not start on Karaf 4.5 with them.

**D3 Convert three APIs only.** `javax.ws.rs`, `javax.servlet` and `javax.xml.bind` become `jakarta`. The trial ran with everything else on `javax`: `annotation`, `inject`, `mail`, `json`, `validation`, `transaction`. OSGi `Import-Package` ranges, SCR descriptors, `feature.xml` files, templates (`*.hbs`) and string literals are converted too.

**D4 Old JAXB for libraries.** A library that needs `javax.xml.bind` gets it from the ServiceMix bundles, as in the trial. docx4j is the known open case (finding F13).

**D5 No maintenance of the old line.** Decided by Robert Csakany on 2026-12-30: no support for the old Karaf, so there are no maintenance branches. Published `javax` releases stay available, but get no fixes. Because of that, `develop` must stay releasable until all pull requests are ready: they are merged together, and the last release before the merge is named in the migration guide. The 18 modules whose published result changes get the next major version. The 20 script-only modules and `judo-meta-jsl` change only their tests and keep their version, because a new major version of a model would force everything that uses it to be rebuilt.

**D6 JNG-6488 step 3 comes first.** Guice 6 and Guava 33 change the same Karaf features. JNG-6488 is done.

**D7 One variant.** Only the Jakarta variant is published, no `javax` twin per release. `guice-cxf` and `guice-jetty` move to CXF 4 and Jetty 12 together with the rest, coordinated with `standalone-guice-runtime`, which is developed at the same time.

**D9 What the script alone is enough for.** Tried on JDK 21 with the published versions of the other modules: 20 modules build and pass their tests after the script. In 17 of them the log confirms Karaf 4.5.1. `judo-meta-query` and `mapper` pass, but keep no Karaf log. `judo-rdbms-schema` has no test in Karaf. `osgi-email`, `judo-tatami` and `judo-meta-jsl` need more, see their module tasks.

**D10 CXF features belong to `karaf-features`.** All other feature files for third-party libraries are there. The repository is `mvn:hu.blackbelt.karaf.features/apache-cxf-features/${karaf-features-version}/xml/features`; it replaces `mvn:org.apache.cxf.karaf/apache-cxf/...` and needs `jackson-features` next to it. The feature names stay the same, but only the ones JUDO uses exist.

**D11 Branch versions.** The local build uses the snapshots of the other modules, but CI uses the versions in `pom.xml`. After each group of ranks, the `<name>-version` properties of the next modules are set to the versions published from this branch (`..._feature_JNG_6548_Karaf45Jakarta`). Otherwise their CI runs with the old `develop` versions and fails. The release after the merge replaces them.

**D8 Known start problem.** Starts of Northwind sometimes stall, also on Karaf 4.4 (JNG-6526). A stalled start is repeated and counted, not treated as a failure of this change.

## Risks / Trade-offs

- Spring stays on 5.3, which gets no free updates any more. Spring 6 needs Jakarta transactions, but Pax TransX is still `javax`.
- PostgreSQL, the reference projects, frontends and performance were not part of the trial.
- Missing `Import-Package` changes only show at runtime. Integration tests must start every feature, not only compile.
- 39 modules on one branch drift from `develop`. The branch should be short-lived.

## Batch run

JDK 21. Expect stops: this change is not mechanical everywhere.

