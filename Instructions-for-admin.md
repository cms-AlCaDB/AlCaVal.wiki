## Links
Development: 
* Manage owner/admins: https://webservices-portal.web.cern.ch/paas/alcaval-dev
* Openshift resources: https://paas.cern.ch/k8s/cluster/projects/alcaval-dev
* People with manager role: [managers](https://groups-portal.web.cern.ch/group/08da3ca6-f490-4cc0-8f64-9fa3fe16ba8a/details)

Production:
* Manage owner/admins: https://webservices-portal.web.cern.ch/paas/alcaval
* Openshift resources: https://paas.cern.ch/k8s/cluster/projects/alcaval
* People with manager role: [managers](https://groups-portal.web.cern.ch/group/08da31b7-6d3f-4bee-8805-2b063da524cf/details)

## Secrets
Sensitive data provided to the application via secrets and it can be modified from here: \
Prod: https://paas.cern.ch/k8s/ns/alcaval-dev/secrets/client-secret-file \
Dev: https://paas.cern.ch/k8s/ns/alcaval-dev/secrets/client-secret-file \
Once you modify any secret, you will need to re-deploy the application from: \
Prod: [DeploymentConfig](https://paas.cern.ch/k8s/ns/alcaval/deploymentconfigs/alcaval) \
Dev: [DeploymentConfig](https://paas.cern.ch/k8s/ns/alcaval-dev/deploymentconfigs/alcaval-dev) \
Click on `Actions` -> `Start rollout`.

## Re-start the build manually
When any changes are pushed to dev or main branch of the repository, application will be restarted automatically.
This is because it is triggered by web-hooks. In case web-hooks are not functioning, you can restart the application using following links.

Prod: https://paas.cern.ch/k8s/ns/alcaval/buildconfigs/alcaval \
Dev: https://paas.cern.ch/k8s/ns/alcaval-dev/buildconfigs/alcaval-dev \
Click on `Actions` -> `Start build` to restart the build manually.