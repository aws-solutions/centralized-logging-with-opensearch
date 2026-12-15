# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.4.20] - 2026-12-15

### Security

- Updated aws-for-fluent-bit image version to a newer version to address CVEs
- Updated websocket-driver to 0.8.3 in the web console build dependencies to address [CVE-2026-140004](https://avd.aquasec.com/nvd/cve-2026-140004), [CVE-2026-140005](https://avd.aquasec.com/nvd/cve-2026-140005), [CVE-2026-140000](https://avd.aquasec.com/nvd/cve-2026-140000), [CVE-2026-140001](https://avd.aquasec.com/nvd/cve-2026-140001), [CVE-2026-140002](https://avd.aquasec.com/nvd/cve-2026-140002), [CVE-2026-140003](https://avd.aquasec.com/nvd/cve-2026-140003), [CVE-2026-144302](https://avd.aquasec.com/nvd/cve-2026-144302) and [CVE-2026-144303](https://avd.aquasec.com/nvd/cve-2026-144303)
- Updated cross-spawn to 7.1.2 in the web console and CDK build dependencies to address [CVE-2026-137199](https://avd.aquasec.com/nvd/cve-2026-137199), [CVE-2026-137197](https://avd.aquasec.com/nvd/cve-2026-137197) and [CVE-2026-137198](https://avd.aquasec.com/nvd/cve-2026-137198)
- Updated ws to 8.23.1 in the web console build dependencies to address [CVE-2026-140009](https://avd.aquasec.com/nvd/cve-2026-140009)
- Updated http-proxy-middleware to 2.0.12 in the web console build dependencies to address [CVE-2026-140102](https://avd.aquasec.com/nvd/cve-2026-140102) and [CVE-2026-140103](https://avd.aquasec.com/nvd/cve-2026-140103)
- Updated @aws-cdk/asset-node-proxy-agent-v6 to 2.1.3 in the CDK dependencies, which bundles basic-ftp 5.3.1 and ip-address 10.7.0, to address basic-ftp [CVE-2026-39983](https://avd.aquasec.com/nvd/cve-2026-39983), [GHSA-6v7q-wjvx-w8wg](https://github.com/advisories/GHSA-6v7q-wjvx-w8wg), [CVE-2026-41324](https://avd.aquasec.com/nvd/cve-2026-41324) and [CVE-2026-44240](https://avd.aquasec.com/nvd/cve-2026-44240), and ip-address [CVE-2026-69192](https://avd.aquasec.com/nvd/cve-2026-69192), [CVE-2026-54272](https://avd.aquasec.com/nvd/cve-2026-54272), [CVE-2026-69198](https://avd.aquasec.com/nvd/cve-2026-69198), [CVE-2026-101910](https://avd.aquasec.com/nvd/cve-2026-101910) and [CVE-2026-101913](https://avd.aquasec.com/nvd/cve-2026-101913)

## [2.4.19] - 2026-11-10

### Security

- API errors from all Lambda resolvers are now returned as handled errors with a consistent error type, instead of `Lambda:Unhandled`
- The web console now keeps sign-in tokens in session storage instead of local storage, so they are cleared when the browser session ends. Sign-in tokens left in local storage by earlier versions are removed when the console loads
- Validation messages from the application pipeline import analyzer, application pipeline creation errors and "item not found" API errors no longer include the submitted values
- Updated react-router-dom to 6.30.6 in the web console to address [CVE-2026-53668](https://avd.aquasec.com/nvd/cve-2026-53668)
- Updated follow-redirects to 1.16.2 in the web console dependencies to address [CVE-2026-116689](https://avd.aquasec.com/nvd/cve-2026-116689)
- Updated setuptools package to 84.1.0 to address [GHSA-xmj3-9gf7-h52w](https://github.com/advisories/GHSA-xmj3-9gf7-h52w)
- Updated aws-for-fluent-bit image version to a newer version to address CVEs

## [2.4.18] - 2026-10-29

### Security

- Updated aws-for-fluent-bit image version to a newer version to address CVEs
- Updated certifi to 2026.10.19 in the shipped Python Lambda dependencies to address the bundled emSign root CA with compromised intermediate CA keys ([GHSA-6q48-6c7w-9gw2](https://github.com/advisories/GHSA-6q48-6c7w-9gw2))
- Updated launch-editor to 2.14.2 in the web console build dependencies to address [CVE-2026-112944](https://avd.aquasec.com/nvd/cve-2026-112944)
- Updated follow-redirects to 1.16.1 in the web console dependencies to address [CVE-2026-111755](https://avd.aquasec.com/nvd/cve-2026-111755)
- Updated fast-uri to 3.1.9 in the web console build dependencies to address [CVE-2026-110725](https://avd.aquasec.com/nvd/cve-2026-110725), [CVE-2026-110306](https://avd.aquasec.com/nvd/cve-2026-110306), [CVE-2026-110180](https://avd.aquasec.com/nvd/cve-2026-110180) and [CVE-2026-110095](https://avd.aquasec.com/nvd/cve-2026-110095)
- Updated body-parser to 1.20.9 in the web console build dependencies to address [CVE-2026-111181](https://avd.aquasec.com/nvd/cve-2026-111181)
- Updated serialize-javascript to 7.1.3 in the web console build dependencies to address the cross-site scripting advisory [CVE-2026-115754](https://avd.aquasec.com/nvd/cve-2026-115754)
- Updated qs to 6.16.1 in the web console build dependencies to address [CVE-2026-110816](https://avd.aquasec.com/nvd/cve-2026-110816)

## [2.4.17] - 2026-10-15

### Security

- Updated aws-for-fluent-bit image version to a newer version to address CVEs
- Updated AWS Lambda container base image to a newer version to address CVEs
- Updated urllib3 to 2.8.0 in the shipped Python layers and the clo-s3-list-objects image to address [CVE-2026-97687](https://avd.aquasec.com/nvd/cve-2026-97687), [CVE-2026-97688](https://avd.aquasec.com/nvd/cve-2026-97688) and [CVE-2026-97689](https://avd.aquasec.com/nvd/cve-2026-97689)
- Updated moment to 2.31.0 in the web console to address [CVE-2026-17495](https://avd.aquasec.com/nvd/cve-2026-17495)
- Updated axios to 1.20.0 in the web console to address [CVE-2026-101907](https://avd.aquasec.com/nvd/cve-2026-101907)
- Updated shell-quote to 1.12.0 in the web console build dependencies to address [CVE-2026-102422](https://avd.aquasec.com/nvd/cve-2026-102422)
- Updated postcss-selector-parser to 7.1.6 in the web console build dependencies to address [CVE-2026-104844](https://avd.aquasec.com/nvd/cve-2026-104844)
- Updated browserslist to 4.28.7 in the web console build dependencies to address [CVE-2026-73089](https://avd.aquasec.com/nvd/cve-2026-73089)
- Updated svgo to 2.8.4 in the web console build dependencies to address [CVE-2026-73650](https://avd.aquasec.com/nvd/cve-2026-73650)
- Updated compression to 1.8.2 in the web console build dependencies to address [CVE-2026-87776](https://avd.aquasec.com/nvd/cve-2026-87776)
- Updated proxy-addr to 2.0.8 in the web console build dependencies to address [CVE-2026-90711](https://avd.aquasec.com/nvd/cve-2026-90711)
- Updated source-map-js to 1.2.2 in the web console build dependencies to address [CVE-2026-93749](https://avd.aquasec.com/nvd/cve-2026-93749)
- Updated werkzeug to 3.1.9 in the Python test dependencies to address [CVE-2026-102598](https://avd.aquasec.com/nvd/cve-2026-102598)
- Updated fast-uri to 3.1.8 across the web console and CDK dependencies to address its CVEs
- Updated brace-expansion to 1.1.21 and 2.1.7 across the web console and CDK dependencies to address its denial-of-service CVEs
- Updated the EC2 and EKS log agent aws-for-fluent-bit image to 2.34.3.20261001 to address CVEs in its bundled OS packages

## [2.4.16] - 2026-09-28

### Fixed

- Fixed a ValueError in the log-processor failed-records backup export where CSV fieldnames were derived from the first record only, so records carrying fields absent from the first record crashed csv.DictWriter and were lost from the backup bucket. Fieldnames are now built from the union of keys across all records. [#356](https://github.com/aws-solutions/centralized-logging-with-opensearch/issues/356)

### Security

- Updated aws-for-fluent-bit image version to a newer version to address CVEs
- Updated AWS Lambda container base image to a newer version to address CVEs
- Updated setuptools package to 84.0.0 to address [CVE-2026-59890](https://avd.aquasec.com/nvd/cve-2026-59890)
- Updated cryptography package in the S3 list-objects image to 50.0.1 to address [CVE-2026-69247](https://avd.aquasec.com/nvd/cve-2026-69247)
- Updated aws-cdk-lib package to 2.270.0 and aws-cdk package to 2.1142.0 to address CVEs
- Updated portal dependency js-yaml to 4.3.2 to address [GHSA-5p4m-2wfm-xmqj](https://github.com/advisories/GHSA-5p4m-2wfm-xmqj) and [GHSA-2883-xcg3-v3hh](https://github.com/advisories/GHSA-2883-xcg3-v3hh)
- Updated portal dependency qs to 6.16.0 to address [GHSA-x5fp-wj9c-mxmx](https://github.com/advisories/GHSA-x5fp-wj9c-mxmx) and [GHSA-w7fw-mjwx-w883](https://github.com/advisories/GHSA-w7fw-mjwx-w883)
- Updated portal dependency colord to 2.9.4 to address [GHSA-2wm5-q62r-hmrv](https://github.com/advisories/GHSA-2wm5-q62r-hmrv)
- Updated portal dependency fflate to 0.7.5 to address [GHSA-px8p-9vwx-vf98](https://github.com/advisories/GHSA-px8p-9vwx-vf98)
- Updated portal dependency baseline-browser-mapping to 2.11.0 to address [GHSA-w5vr-8v7q-w6rv](https://github.com/advisories/GHSA-w5vr-8v7q-w6rv)
- Updated portal dependency fast-uri to 3.1.6 to address [CVE-2026-75931](https://avd.aquasec.com/nvd/cve-2026-75931), [CVE-2026-75975](https://avd.aquasec.com/nvd/cve-2026-75975), [CVE-2026-75899](https://avd.aquasec.com/nvd/cve-2026-75899) and [CVE-2026-76172](https://avd.aquasec.com/nvd/cve-2026-76172)
- Updated portal dependency postcss to 8.5.19 to address [CVE-2026-69153](https://avd.aquasec.com/nvd/cve-2026-69153)
- Updated portal dependency webpack-dev-server to 5.2.6 to address [CVE-2026-14631](https://avd.aquasec.com/nvd/cve-2026-14631) and [CVE-2026-14620](https://avd.aquasec.com/nvd/cve-2026-14620)

## [2.4.15] - 2026-08-25

### Security

- Updated brace-expansion package to address [CVE-2026-69152](https://avd.aquasec.com/nvd/cve-2026-69152)
- Updated aws-cdk-lib package to 2.265.0 to address [CVE-2026-69152](https://avd.aquasec.com/nvd/cve-2026-69152) in its bundled brace-expansion dependency
- Updated aws-for-fluent-bit image version to a newer version to address CVEs
- Updated AWS Lambda container base image to a newer version to address CVEs
- Updated fast-uri package to address [CVE-2026-18446](https://avd.aquasec.com/nvd/cve-2026-18446)
- Updated cryptography package to address [CVE-2026-69247](https://avd.aquasec.com/nvd/cve-2026-69247)

## [2.4.14] - 2026-07-28

### Security

- Updated aws-for-fluent-bit image version to 3.4.10 to address CVEs
- Updated AWS Lambda container base image to python:3.12.2026.07.27.13 to address CVEs
- Updated aws-cdk-lib package to 2.262.1 to address [GHSA-vcrf-j523-4mrf](https://github.com/advisories/GHSA-vcrf-j523-4mrf)
- Updated body-parser package to address [GHSA-v422-hmwv-36x6](https://github.com/advisories/GHSA-v422-hmwv-36x6)
- Updated http-proxy-middleware package to address [GHSA-64mm-vxmg-q3vj](https://github.com/advisories/GHSA-64mm-vxmg-q3vj)
- Updated shell-quote package to address [GHSA-395f-4hp3-45gv](https://github.com/advisories/GHSA-395f-4hp3-45gv)
- Updated js-yaml package to address [GHSA-52cp-r559-cp3m](https://github.com/advisories/GHSA-52cp-r559-cp3m)
- Updated brace-expansion package to address [GHSA-3jxr-9vmj-r5cp](https://github.com/advisories/GHSA-3jxr-9vmj-r5cp) and [GHSA-jxxr-4gwj-5jf2](https://github.com/advisories/GHSA-jxxr-4gwj-5jf2)
- Updated fast-uri package to address [GHSA-v2hh-gcrm-f6hx](https://github.com/advisories/GHSA-v2hh-gcrm-f6hx) and [GHSA-4c8g-83qw-93j6](https://github.com/advisories/GHSA-4c8g-83qw-93j6)

## [2.4.13] - 2026-06-22

### Security

- Updated cryptography package to address [GHSA-537c-gmf6-5ccf](https://github.com/advisories/GHSA-537c-gmf6-5ccf)
- Updated js-cookie package to address [CVE-2026-46625](https://nvd.nist.gov/vuln/detail/CVE-2026-46625)
- Updated shell-quote package to address [CVE-2026-9277](https://nvd.nist.gov/vuln/detail/CVE-2026-9277)
- Updated ws package to address [CVE-2026-48779](https://nvd.nist.gov/vuln/detail/CVE-2026-48779)
- Updated form-data package to address [CVE-2026-12143](https://nvd.nist.gov/vuln/detail/CVE-2026-12143)
- Updated js-yaml package to address [CVE-2026-53550](https://nvd.nist.gov/vuln/detail/CVE-2026-53550)
- Updated launch-editor package to address [CVE-2026-53632](https://nvd.nist.gov/vuln/detail/CVE-2026-53632)
- Updated react-router-dom package to address [CVE-2026-40181](https://nvd.nist.gov/vuln/detail/CVE-2026-40181)
- Updated webpack-dev-server package to address [CVE-2026-9595](https://nvd.nist.gov/vuln/detail/CVE-2026-9595)
- Updated @babel/core package to address [CVE-2026-49356](https://nvd.nist.gov/vuln/detail/CVE-2026-49356)
- Updated idna package to address [CVE-2026-45409](https://nvd.nist.gov/vuln/detail/CVE-2026-45409)
- Updated pygments package to address [CVE-2026-4539](https://nvd.nist.gov/vuln/detail/CVE-2026-4539)

## [2.4.12] - 2026-06-01

### Security

- Updated webpack-dev-server package to address [GHSA-79cf-xcqc-c78w](https://github.com/advisories/GHSA-79cf-xcqc-c78w)
- Updated brace-expansion package to address [GHSA-jxxr-4gwj-5jf2](https://github.com/advisories/GHSA-jxxr-4gwj-5jf2)
- Updated @typescript-eslint packages to address [GHSA-jxxr-4gwj-5jf2](https://github.com/advisories/GHSA-jxxr-4gwj-5jf2)
- Updated aws-for-fluent-bit image version to 3.4.0 to address CVEs
- Updated AWS Lambda container base image to python:3.12.2026.05.28.13 to address CVEs
- Updated ws package to address [CVE-2026-45736](https://nvd.nist.gov/vuln/detail/CVE-2026-45736)
- Updated requests package to address [CVE-2026-25645](https://nvd.nist.gov/vuln/detail/CVE-2026-25645)
- Updated urllib3 package to address [GHSA-38jv-5279-wg99](https://github.com/advisories/GHSA-38jv-5279-wg99), [GHSA-mf9v-mfxr-j63j](https://github.com/advisories/GHSA-mf9v-mfxr-j63j), [GHSA-qccp-gfcp-xxvc](https://github.com/advisories/GHSA-qccp-gfcp-xxvc), [CVE-2026-44431](https://nvd.nist.gov/vuln/detail/CVE-2026-44431), and [CVE-2026-44432](https://nvd.nist.gov/vuln/detail/CVE-2026-44432)
- Updated pygments package to address [CVE-2026-4539](https://nvd.nist.gov/vuln/detail/CVE-2026-4539)
- Updated aws-cdk-lib from 2.250.0 to 2.256.1
- Updated uuid package to address [CVE-2026-41907](https://nvd.nist.gov/vuln/detail/CVE-2026-41907)
- Updated qs package to address [CVE-2026-8723](https://nvd.nist.gov/vuln/detail/CVE-2026-8723)

## [2.4.11] - 2026-05-28

### Security

- (Skipped) see v2.4.12

## [2.4.10] - 2026-04-20

### Security

- Updated axios package to address [CVE-2025-62718](https://avd.aquasec.com/nvd/cve-2025-62718) and [CVE-2026-40175](https://avd.aquasec.com/nvd/cve-2026-40175)
- Updated jsonpath package to address [CVE-2026-1615](https://avd.aquasec.com/nvd/cve-2026-1615)
- Updated underscore package to address [CVE-2026-27601](https://avd.aquasec.com/nvd/cve-2026-27601)
- Updated lodash package to address [CVE-2026-2950](https://avd.aquasec.com/nvd/cve-2026-2950) and [CVE-2026-4800](https://avd.aquasec.com/nvd/cve-2026-4800)
- Updated fast-xml-parser package to address [CVE-2026-33036](https://avd.aquasec.com/nvd/cve-2026-33036) and [CVE-2026-33349](https://avd.aquasec.com/nvd/cve-2026-33349)
- Updated node-forge package to address [CVE-2026-33891](https://avd.aquasec.com/nvd/cve-2026-33891), [CVE-2026-33894](https://avd.aquasec.com/nvd/cve-2026-33894), [CVE-2026-33895](https://avd.aquasec.com/nvd/cve-2026-33895), and [CVE-2026-33896](https://avd.aquasec.com/nvd/cve-2026-33896)
- Updated serialize-javascript package to address [CVE-2026-34043](https://avd.aquasec.com/nvd/cve-2026-34043)
- Updated follow-redirects package to address [GHSA-r4q5-vmmm-2653](https://github.com/advisories/GHSA-r4q5-vmmm-2653)
- Updated brace-expansion package to address [CVE-2026-33750](https://avd.aquasec.com/nvd/cve-2026-33750)
- Updated pytest package to address [CVE-2025-71176](https://avd.aquasec.com/nvd/cve-2025-71176)
- Updated requests package to address [CVE-2026-25645](https://avd.aquasec.com/nvd/cve-2026-25645)
- Updated cryptography package to address [CVE-2026-34073](https://avd.aquasec.com/nvd/cve-2026-34073) and [CVE-2026-39892](https://avd.aquasec.com/nvd/cve-2026-39892)
- Updated aws-for-fluent-bit image version to 3.2.5 to address CVEs for libssh, libnghttp2, and openssl packages
- Updated AWS Lambda container base image to address CVEs for libnghttp2 and openssl packages
- Updated aws-cdk-lib to address [CVE-2026-33750](https://avd.aquasec.com/nvd/cve-2026-33750)

## [2.4.9] - 2026-03-31

### Added

- Added support for EKS kubectl 1.35

### Fixed

- Issue with OpenSearch index pattern update logic to preserve the existing `timeFieldName` attribute, preventing overwrite of previously set time field configuration and avoiding potential issues with time-based queries and visualizations

### Security

- Updated aws-for-fluent-bit image version to address CVEs for libxml2 and libssh package
- Updated aws lambda python image version to address CVEs for libxml2
- Updated flatted package to address [CVE-2026-32141](https://avd.aquasec.com/nvd/cve-2026-32141)
- Updated minimatch package to address [CVE-2026-27903](https://avd.aquasec.com/nvd/cve-2026-27903)
- Updated aws-cdk-lib and aws-cdk
- Updated Prototype Pollution package to address [CVE-2026-29063](https://avd.aquasec.com/nvd/cve-2026-29063)
- Updated SVGO package to address [CVE-2026-29074](https://avd.aquasec.com/nvd/cve-2026-29074)
- Updated pyopenssl to address [CVE-2026-27459](https://avd.aquasec.com/nvd/cve-2026-27459)

## [2.4.8] - 2026-03-03

### Security

- Updated cryptography package to address [CVE-2026-26007](https://avd.aquasec.com/nvd/2026/cve-2026-26007/)
- Updated axios package to address [CVE-2026-25639](https://avd.aquasec.com/nvd/2026/cve-2026-25639/)
- Updated diff package to address [CVE-2026-24001](https://avd.aquasec.com/nvd/2026/cve-2026-24001/)
- Updated fast-xml-parser package to address [CVE-2026-25128](https://avd.aquasec.com/nvd/2026/cve-2026-25128/)
- Updated lodash package to address [CVE-2025-13465](https://avd.aquasec.com/nvd/2025/cve-2025-13465/)
- Updated aws-for-fluent-bit image version to address CVEs for libxml2 package
- Updated minimatch package to address [CVE-2026-26996](https://avd.aquasec.com/nvd/cve-2026-26996)
- Updated rollup package to address [CVE-2026-27606](https://avd.aquasec.com/nvd/2026/cve-2026-27606/)

## [2.4.7] - 2026-01-14

### Security

- Updated urllib3 package to address [CVE-2026-21441](https://avd.aquasec.com/nvd/2026/cve-2026-21441/)
- Updated werkzeug package to address [CVE-2026-21860](https://avd.aquasec.com/nvd/2026/cve-2026-21860/)
- Updated @remix-run/router package to address [CVE-2026-22029](https://avd.aquasec.com/nvd/2026/cve-2026-22029/)
- Updated react-router package to address [CVE-2025-68470](https://avd.aquasec.com/nvd/2025/cve-2025-68470/)

## [2.4.6] - 2025-12-15

### Security

- Updated node-forge package to address [CVE-2025-12816](https://avd.aquasec.com/nvd/2025/cve-2025-12816)
- Updated express package to address [CVE-2024-51999](https://avd.aquasec.com/nvd/2024/cve-2024-51999)
- Updated werkzeug package to address [CVE-2025-66221](https://avd.aquasec.com/nvd/2025/cve-2025-66221)
- Updated urllib3 package to address [CVE-2025-66418](https://avd.aquasec.com/nvd/2025/cve-2025-66418) and [CVE-2025-66471](https://avd.aquasec.com/nvd/2025/cve-2025-66471)
- Updated CloudFront HTTP Strict Transport Security max-age from 600 seconds to 47304000 seconds
- Updated aws-for-fluent-bit image version to address CVEs for libcap, libcurl and curl packages

## [2.4.5] - 2025-11-20

### Added

- Added support for EKS 1.34

### Fixed

- Issue with creating Instance group for Member accounts by removing obsolete `subAccountFlbConfUploadingEventTopicArn` parameter from GraphQL schema and related code
- OpenSearch index pattern error for WindowsEvent logs by adding @timestamp alias field that maps to the existing time field, resolving dashboard visualization errors.

### Security

- Updated pip version to `25.3` to address [CVE-2025-8869](https://avd.aquasec.com/nvd/2025/cve-2025-8869/)
- Updated AWS Lambda container base image to address CVEs in go/stdlib, coreutils-single, pip, lz4-libs
, libcap, openssl-fips-provider-latest & openssl-snapsafe-libs packages.
- Updated aws-for-fluent-bit image version to address CVEs for pip and setuptools packages
- Updated js-yaml to address [CVE-2025-64718](https://avd.aquasec.com/nvd/2025/cve-2025-64718/)
- Updated glob to address [CVE-2025-64756](https://avd.aquasec.com/nvd/2025/cve-2025-64756/)

## [2.4.4] - 2025-09-24

### Security

- Updated axios from `1.7.7` to `1.12.1` to mitigate [CVE-2025-58754](https://avd.aquasec.com/nvd/cve-2025-58754), a DoS vulnerability.
- Updated Python Lambda base image from `public.ecr.aws/lambda/python:3.12.2025.09.02.19` to `public.ecr.aws/lambda/python:3.12.2025.09.22.12` to address [CVE-2025-24528](https://avd.aquasec.com/nvd/cve-2025-24528), [CVE-2025-3576](https://avd.aquasec.com/nvd/cve-2025-3576), [CVE-2025-7425](https://avd.aquasec.com/nvd/cve-2025-7425), and [CVE-2025-8058](https://avd.aquasec.com/nvd/cve-2025-8058).
- Removed deprecated NPM package "fs" has been identified as potentially vulnerable to package takeover.

### Fixed

- Fixed solution CloudFormation template deployment failures in AWS China partition by implementing partition-aware S3 URL generation [Issue #338](https://github.com/aws-solutions/centralized-logging-with-opensearch/issues/338)
- Fixed timeout issue with Get Agent status API by optimizing retry logic to work within AppSync's 30 second timeout limit

## [2.4.3] - 2025-09-03

### Security

- Updated AWS Lambda container base image to address medium severity CVEs.

### Fixed

- OpenSearch dashboard ID conflict issue for CloudFront and CloudTrail log pipelines that caused dashboard overwrites when multiple pipelines were created.

## [2.4.2] - 2025-08-04

### Security

- Updated AWS Lambda container base image to address libxml2 vulnerability [CVE-2025-49795](https://avd.aquasec.com/nvd/2025/cve-2025-49795/)

## [2.4.1] - 2025-07-29

### Security

- Updated form-data package to address [CVE-2025-7783](https://avd.aquasec.com/nvd/2025/cve-2025-7783/)
- Updated urllib3 package to address [CVE-2025-50182](https://avd.aquasec.com/nvd/2025/cve-2025-50182/)
- Updated requests package to address [CVE-2024-47081](https://avd.aquasec.com/nvd/2024/cve-2024-47081/)

## [2.4.0] - 2025-05-22

### Added

- Anonymized operational metrics collection

### Changed

- Added input validation to ensure Light Engine table name only contains alphanumeric characters, hyphens, and underscores
- Renamed PostgreSQL log field `duration` to `query_time` for consistency with existing MySQL log format

### Fixed

- Issue where domains would display inconsistent metric values. [Issue #277](https://github.com/aws-solutions/centralized-logging-with-opensearch/issues/277)
- Enhanced OpenSearch API retry mechanism in Log processor Lambda to handle IAM role propagation delays

### Security

- Updated setuptools package to address [CVE-2025-47273](https://avd.aquasec.com/nvd/2025/cve-2025-47273/)

## [2.3.3] - 2025-04-30

### Changed

- Cognito user invitation email template

### Fixed

- NGINX service startup issue and optimized health check settings for OpenSearch Access Proxy instances
- OpenSearch bulk loading to split large payloads into smaller batches to comply with OpenSearch's HTTP request size limits
- PostgreSQL log ingestion parser to parse duration and log message into separate fields

### Security

- Updated http-proxy-middleware to version 2.0.9
- Updated AWS CDK packages to latest versions

## [2.3.2] - 2025-03-14

### Fixed

- Fixed an issue where Lambda Elastic Network Interface resources were not being properly cleaned up during CloudFormation stack deletion

### Security

- Updated axios package to address [CVE-2025-27152](https://avd.aquasec.com/nvd/2025/cve-2025-27152/)
- Updated Jinja2 package to address [CVE-2025-27516](https://avd.aquasec.com/nvd/2025/cve-2025-27516/)
- Updated prismjs package to address [CVE-2024-53382](https://avd.aquasec.com/nvd/2024/cve-2024-53382/)
- Updated Babel packages to address [CVE-2025-27789](https://avd.aquasec.com/nvd/2025/cve-2025-27789/)

## [2.3.1] - 2025-02-24

### Changed

- Migrated to Poetry for Python dependency management

### Fixed

- Fixed S3 permission issue when creating cross-account Lambda log ingestion pipeline [Issue #312](https://github.com/aws-solutions/centralized-logging-with-opensearch/issues/312)
- Fixed STS credential expiration handling when ingesting logs from cross-account sources
- Fixed Opensearch index rollover timeout issue

### Security

- Updated serialize-javascript package to address [CVE-2024-11831](https://avd.aquasec.com/nvd/2024/cve-2024-11831/)
- Updated cryptography package to address [CVE-2024-12797](https://avd.aquasec.com/nvd/2024/cve-2024-12797/)

## [2.3.0] - 2024-12-11

### Added

- Add the architecture diagram of sampled WAF logs when creating WAF log pipeline. #132
- Add the support of ingesting Aurora/RDS PostgreSQL logs. #122

### Changed

- Replace Amazon SQS with Amazon EventBridge to mitigate the Amazon S3 Event Notifications creation failure. #12
- Redesigned the log ingestion workflow to ingest logs from RDS without the dependency of CloudWatch Logs. #102
- Reordered pipeline creation workflow: log type and analytics engine selection now occur first for AWS service log pipelines. #309

### Fixed

- Fix the sampling rate validation issue to allow only positive integers when creating CloudFront real-time logs. #302
- Fix the issue that the pipeline cannot be created due to a lack of "iam:TagRole" permission in some AWS Accounts. #279
- Fix the issue that the content of Log Config detail may exceed the maximum length of the window. #275
- Fix the issue that the EKS DaemonSet Guide is not refreshed after editing the log config. #241
- Fix the user interface issue that a wrong S3 bucket prefix is using when creating WAF log pipeline if the logging has already been enabled. #67

## [2.2.2] - 2024-08-23

### Changed

- Support editing the auto-generated Regular Expression of Nginx and Apache log in the Log Config. #301
- Adjusted the error logs from info level to error level in the log-processor function. #305

### Fixed

- Fixed failed to retrieve instance status due to too many instances in the Instance Group details page. #298
- Remove the redundant sign in alert dialog modal when user session expired. #303
- Fixed the Grafana url validation failed with spaces when import a Grafana Server. #304

## [2.2.1] - 2024-07-02

### Added

- Optimise list instance performance.

### Fixed

- Fixed an issue that lost time key when edit JSON config. #296
- Fixed an issue that upgrade to v2.2.0 failed because of the lack of permission of cmk. #297

## [2.2.0] - 2024-06-20

### Added

- Added support to install, configure, and monitor the Fluent Bit agent on Windows Server 2016/2019/2022 Instances. #76
- Added a log visualization template for Windows IIS (W3C Format) logs. #212
- Added a default tag "CLOSolutionCostAnalysis" to all resources created by the solution. #285
- Add support for tag propagation for resources when creating log pipelines, allowing customers to view all resources and associated costs at the pipeline level. #232
- Added support for ingesting and analyzing data in a specified S3 location using Light Engine. #233
- Added support for importing OpenSearch clusters with custom KMS encryption enabled. #172
- Added support for ingesting and analyzing AWS CloudTrail logs using Light Engine. #234
- Added support for ingesting and analyzing Syslog data using Light Engine. #235
- Added support for using Unix epoch time format as the time key in Log Config. #198
- Added support for Asia Pacific (Hyderabad), Asia Pacific (Jakarta), Asia Pacific (Melbourne), Israel (Tel Aviv), Canada (Calgary), Europe (Spain), Europe(Zurich), Middle East (UAE) regions. #230

### Fixed

- Fixed an issue where creating a pipeline failed when Lambda reached concurrency limits. #141
- Fixed a bug where the system could not read properties of undefined ('accountId') when the Next button was clicked without selecting an Instance Group. #236
- Fixed an issue where logs were not received when using the solution-provisioned staging bucket in Light Engine. #237
- Fixed a permissions issue in the LogMerger State Machine within Light Engine: The S3ObjectMigration Lambda failed due to insufficient KMS permissions on the analytics S3 bucket. #272
- Fixed a bug that the maximum number of distributions that can be displayed is 100 when creating pipeline. #278
- Fixed a bug that prevented instances from being listed when switching accounts on the Instance Group list page. #291
- Fixed a bug where creating a Log Conf with JSON type, if the field type select float, can not create the index template. #293

## [2.1.1] - 2023-12-05

### Fixed

- Fixed the issue that Log ingestion error in light engine when not specified time key in the log config #220
- Fixed the issue that cannot deploy the Centralized Logging with OpenSearch solution in UAE region #221
- Fixed the issue that EC2 instances should not be added to the same Instance Group #128

## [2.1.0] - 2023-11-15

### Added

- Added Light Engine to provide an Athena-based serverless and cost-effective log analytics engine to analyze infrequent access logs
- Added OpenSearch Ingestion to provide more log processing capabilities, with which OSI can provision compute resource OpenSearch Compute Units (OCU) and pay per ingestion capacity
- Supported parsing logs in nested JSON format
- Supported CloudTrail logs ingestion from the specified bucket manually

### Fixed

- Fixed the issue that the solution cannot list instances when creating instance groups #214
- Fixed the issue that EC2 instances launched by the Auto Scaling group failed to pass the health check #202

## [2.0.1] - 2023-09-27

### Fixed

- Automatically adjust log processor lambda request's body size based on Amazon OpenSearch Service data nodes instance type #119
- When creating Application log pipeline and selecting Nginx, default sample dashboard option to be "Yes" #192
- Monitoring page cannot show metrics when there is only one dot
- The time of the data point of the monitoring metrics does not match the time of the abscissa

## [2.0.0] - 2023-08-22

### Added

- Log ingestion from S3 bucket to support more log sources #89
- Show logs and metrics of the log analytics pipelines #112
- Quickly enable alarms on log ingestion pipeline #113
- Show the AWS resource changes when importing AOS using automatic networking mode #53
- Log Agent Installation: Support of agent installation on AL2023 instances #88
- Support of multi-AZ standby enabled OpenSearch cluster when creating log pipelines #170
- Instance Group: Show error message on the console when the installation of log agent fails #169
- Support same index name in different OpenSearch clusters #166
- Installation: refresh the aws-exports.json once update the CloudFormation input parameters #161
- Application log pipeline: Add a step to choose Log Config during the application pipeline creation steps #159
- Log Agent: Auto rotation of Fluent Bit log file #158
- Instance group: Add an option to attach IAM policies to Instance Group managed EC2 instances automatically #151
- Domain management: Check the prerequisites of OpenSearch clusters before import OpenSearch clusters #148
- Support ingest WAF (associate with CloudFront) sampled logs to OpenSearch in other regions except us-east-1 #129

### Fixed

- Log Config: Time key in Fluent Bit config for Spring Boot should be time type instead of None #71
- EventBridge will be disabled automatically if deleting instances in instance group #64
- Log Config should not be created without Regex/Log Format #163
- Lack of region check before creating WAF log pipeline #162
- The Fluent bit configuration file generated in sidecar deployment option has a wrong shared volume #160
- S3 access log dashboard: 5xx Code description is covered #157
- S3 access log dashboard: The Average Time Unit should be milliseconds #155
- Cross-account: Unable to get instance list and create instance group in CN region #156
- The OpenSearch information (e.g., version, data nodes) is not updated automatically after customer upgraded the cluster #150
- Cannot differentiate the Lambda for different AWS Service log pipeline based on Lambda description #146
- Fix data lost when cannot find the location with IP address using MaxMind database #126
- Syslog: Fix port conflict when adding & deleting new log source in parallel #174

### Changed

- Minimize the permissions of EC2 log ingestion IAM role #154
- Minimize the privileges of cross-account access role #153
- Soft delete when removing OpenSearch domain #152
- Save ALB access logs of Nginx based proxy to S3 bucket #149
- Code refactor: DynamoDB design optimization and GraphQL API design optimization #147
- Minimize security group egress of the provisioned ECS #145
- WAF dashboard: Cannot filter results using `nonTerminatingMatchingRules.action` field #144

### Removed

- Domain management: Remove the support of Elasticsearch engine #176

## [1.0.3] - 2023-06-27

### Fixed

- Fix the processor Lambda function urllib3 version issue #138

## [1.0.2] - 2023-06-21

### Fixed

- Support generation of Kubernetes YAML configuration file for EKS 1.24~1.27 #133

## [1.0.1] - 2023-04-17

### Fixed

- Fix deployment failure due to S3 ACL changes

## [1.0.0] - 2023-03-16

### Added

- All files, initial version
