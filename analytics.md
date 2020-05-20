# Analytics
Analytics is a high level monitoring application dedicated to Open Banking APIs.
It gives you insight of what is happening in your Open Banking eco-system from a API usage and performance.

It provides high level Key Point Indicators (KPIs). What we mean by this is that it won't provide low level KPIs like Grafana and Prometheus.
Analytics uses basic metrics to compute high level KPIs.
You can see this Open Banking analytics at the same level of KPIs than Google analytics.

With this application, you will be able to take decisions base on how your Open Banking APIs are evolving.

## Authorities - first approach (in review)
- PUSH_KPI
- READ_KPI

## Give grant access an user (set the authorities)
To give analytics access to an user it will be necessary set the proper authorities on that entity (user) on AM (Access Management) following the below steps:
1. Access as admin on AM
1. Search the entity (user) on the realm Auth and edit it.
1. 
## Release from master base source
1. Download the base source to create the release
    ```
    git checkout master && git pull
    ```
1. Create a release branch
    ```
    git checkout -b ${BRANCH-RELEASE_NAME}
    ```
1. Push the branch to git
    ```
    git push -f origin ${BRANCH_RELEASE_NAME}
    ```
> The previous steps created a branch base source to release