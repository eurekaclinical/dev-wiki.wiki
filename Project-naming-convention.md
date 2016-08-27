The Eureka! Clinical organization uses the following project naming convention:
* Projects that depend on `eurekaclinical-common` or `eureka clinical-standard-api` and are designed for use across the entire spectrum of `eurekaclinical`-related projects are named `eurekaclinical-*`.
* Projects that depend on `eurekaclinical-common` or `eurekaclinical-standard-api` and are specific to the original `eureka` project are named `eureka-*`.
* In the future, other major components of `eurekaclinical` may be developed that encompass multiple projects. They will be assigned their own naming prefix. 
* I2b2-related projects that do not depend on `eurekaclinical-common` or `eurekaclinical-standard-apis` are named `i2b2-*`.
* Libraries and other projects that are completely general purpose (designed for use outside of `eurekaclinical`) may have their own naming convention. Examples include `javautil` and `scribe-up-ext`.