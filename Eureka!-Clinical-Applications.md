# Overview
Eureka! Clinical implements a growing set of microservices that can be composed into scalable applications for assessing clinical trial feasibility, identifying potential participants for clinical studies, reviewing clinical data, and accessing large datasets for analytics and predictive modeling. Here are some applications that we are working on:

# Eureka! Clinical Analytics
Eureka! Clinical Analytics provides tools for electronic health record (EHR) phenotyping, that is, finding patients of interest that match specified patterns in clinical and administrative EHR data. Eureka stores these patterns in computable form, and it computes them rapidly in clinical datasets and databases, including i2b2 clinical data warehouses. It supports building a repository of phenotypes representing best practices in how to find patient populations of interest.

## Architecture
The diagram below illustrates how Eureka! Clinical components are composed to form this application. Each component depends on the components underneath it in the stack.
![Eureka! Clinical Analytics components](https://github.com/eurekaclinical/dev-wiki/blob/master/images/Analytics%20components.png)

# Eureka! Clinical Integrated i2b2
This customized version of i2b2 1.7.05 supports login using enterprise authentication systems such as CAS, LDAP and Shibboleth, and it provides for a fully automated user registration process that may include presenting the user with a data use agreement. It is deployed at Emory University for its i2b2 cohort discovery service.

## Architecture
The diagram below illustrates how Eureka! Clinical components are composed to form this application. Each component depends on the components underneath it in the stack.
![Eureka! Clinical Integrated i2b2 components](https://github.com/eurekaclinical/dev-wiki/blob/master/images/Integrated%20i2b2%20components.png)