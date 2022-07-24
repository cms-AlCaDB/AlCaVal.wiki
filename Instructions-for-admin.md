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