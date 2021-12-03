# API clients

## Wish list

Features that API clients should support.

### Parameter objects 

API operations that have more than a few (one?) parameters should use an object to contain those parameters, rather than having multiple function parameters. Many languages do not have named parameters, which makes code vulnerable to errors if parameters are reordered. It also makes it hard to read, and to manage optionality when there are multiple unnamed parameters. 

### Enum unknown values

Safety from unknown enum values being received is important as APIs evolve, and a new enum value is sometimes added without versioning the API (because versioning is a pain). Handling unknown enum values as a first-class part of an API protects client applications from unexpected behaviour or crashes when new values are introduced.

An API enum should have an Unknown option, and ideally a way to discover the original unknown value.