# was:

## 2.1.1 List of functional rules
* [/core/http-safety](https://logius-standaarden.github.io/API-Design-Rules/#api-01): Adhere to HTTP safety and idempotency semantics for operations.
* [/core/stateless](https://logius-standaarden.github.io/API-Design-Rules/#api-02): Do not maintain session state on the server.
* [/core/interface-language](https://logius-standaarden.github.io/API-Design-Rules/#api-04): Define interfaces in Dutch unless there is an official English glossary available.
* [/core/naming-resources](https://logius-standaarden.github.io/API-Design-Rules/#api-05): Use nouns to name resources.
* [/core/nested-child](https://logius-standaarden.github.io/API-Design-Rules/#api-06): Use nested URIs for child resources.
* [/core/resource-operations](https://logius-standaarden.github.io/API-Design-Rules/#api-10): Model resource operations as a sub-resource or dedicated resource.
* [/core/doc-language](https://logius-standaarden.github.io/API-Design-Rules/#api-17): Publish documentation in Dutch unless there is existing documentation in English.
* [/core/deprecation-schedule](https://logius-standaarden.github.io/API-Design-Rules/#api-18): Include a deprecation schedule when publishing API changes.
* [/core/transition-period](https://logius-standaarden.github.io/API-Design-Rules/#api-19): Schedule a fixed transition period for a new major API version.
* [/core/hide-implementation](https://logius-standaarden.github.io/API-Design-Rules/#api-53): Hide irrelevant implementation details.
* [/core/naming-collections](https://logius-standaarden.github.io/API-Design-Rules/#api-54): Use plural nouns to name collection resources.
* [/core/changelog](https://logius-standaarden.github.io/API-Design-Rules/#api-55): Publish a changelog for API changes between versions.

## 2.1.2 List of technical rules
* [/core/http-methods](https://logius-standaarden.github.io/API-Design-Rules/#api-03): Only apply standard HTTP methods.
* [/core/doc-openapi](https://logius-standaarden.github.io/API-Design-Rules/#api-16): Use OpenAPI Specification for documentation.
* [/core/uri-version](https://logius-standaarden.github.io/API-Design-Rules/#api-20): Include the major version number in the URI.
* [/core/no-trailing-slash](https://logius-standaarden.github.io/API-Design-Rules/#api-48): Leave off trailing slashes from URIs.
* [/core/publish-openapi](https://logius-standaarden.github.io/API-Design-Rules/#api-51): Publish OAS document at a standard location in JSON-format.
* [/core/semver](https://logius-standaarden.github.io/API-Design-Rules/#api-56): Adhere to the Semantic Versioning model when releasing API changes.
* [/core/version-header](https://logius-standaarden.github.io/API-Design-Rules/#api-57): Return the full version number in a response header.



Geo Module voorbeeld:  
*[/geo/geometric-context](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/geospatial/request-response.md#geometric-context): Place results of a global spatial query in the relevant geometric context
*

## Hypermedia
* [/hypermedia/absolute-uris](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-hypermedia.md#/hypermedia/absolute-uris) (API-70): Provide absolute URIs for hyperlinks
* [/hypermedia/support-hal](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-hypermedia.md#/hypermedia/support-hal) (API-71): Support the HAL media type for every GET response
* [/hypermedia/link-href](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-hypermedia.md#/hypermedia/link-href) (API-72): Provide at least an href attribute for every link object
* [/hypermedia/self-link](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-hypermedia.md#/hypermedia/self-link) (API-73): Provide self-referencing links for all resources
* [/hypermedia/nav-get](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-hypermedia.md#/hypermedia/nav-get) (API-74): Provide navigational links pointing to GET operations only
* [/hypermedia/nav-functional](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-hypermedia.md#/hypermedia/nav-functional) (API-75): Only provide navigational links when there is a clear functional goal
* [/hypermedia/external-links](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-hypermedia.md#/hypermedia/external-links) (API-76): Treat external links as regular resource attributes

## Naming conventions
* [/naming/path-case](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-naming-conventions.md#/naming/path-case) (API-59): Use spinal-case for path segments
* [/naming/path-diacritics](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-naming-conventions.md#/naming/path-diacritics) (API-60): Normalize characters with diacritics to their base characters for path segments
* [/naming/path-symbols](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-naming-conventions.md#/naming/path-symbols) (API-67): Omit symbols and punctuation marks other than hyphens from path segments
* [/naming/api-resource](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-naming-conventions.md#/naming/api-resource) (API-61): Do not explicitly indicate that a resource is an API
* [/naming/file-extensions](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-naming-conventions.md#/naming/file-extensions) (API-62): Do not use file extensions in path segments
* [/naming/abbreviations](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-naming-conventions.md#/naming/abbreviations) (API-63): Do not use nonstandard abbreviations as resource names
* [/naming/query-keys](https://github.com/Geonovum/KP-APIs/blob/master/API-strategie-modules/_extensions_legacy/ext-naming-conventions.md#/naming/query-keys) (API-69): Use lowerCamelCase for query parameter keys
