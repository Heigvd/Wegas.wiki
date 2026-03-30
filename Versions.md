# Current versions

last update : 25.03.2026

## Java
### version
17 temurin

### end of life
at least 31.10.2027 (see https://endoflife.date/eclipse-temurin)

## Typescript
### version
4.6

## React
### version
18.2.0

### end of life
active support : dead since 05.12.2024

security support : alive

## Node
### version
20

see [ci.yml > node-version](https://github.com/Heigvd/colab/blob/main/.github/workflows/ci.yml)

### end of life
active support : dead since 22.10.2024 (see https://endoflife.date/nodejs)

security support : in a few days : 30.04.2026

## PostgreSQL
### version
14 alpine

### end of life
in a few months : 12.11.2026 (see https://endoflife.date/postgresql)

### where
albasim-catalog > charts > wegas > ... > templates > postgres.yaml

## Mongo
### version
4.4

### end of life
dead since 29.02.2024 (see https://endoflife.date/mongodb)

### where
albasim-catalog > charts > wegas > ... > templates > mongo.yaml

# Upgrade
## Java
### direct dependencies
* Jakarta 10.0.0 (see [compatibility matrix](https://en.wikipedia.org/wiki/Jakarta_EE))
  * payara 6.2024.8 (see [jakarta > compatible products > Jakarta EE xx > Jakarta EE 10 Platform Compatible Products > Payara Server Community](https://jakarta.ee/compatibility/))
    * eclipse link (hint in [payara pom.xml (choose the branche)](https://github.com/payara/Payara/blob/main/pom.xml))
    * arquillian (hint in [payara test samples pom.xml (choose the branche)](https://github.com/payara/Payara/blob/main/appserver/tests/payara-samples/pom.xml))