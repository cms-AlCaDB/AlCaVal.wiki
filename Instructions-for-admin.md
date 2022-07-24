## Re-Start the build manually
When any changes are pushed to dev or main branch of the repository, application will be restarted automatically.
This is because it is triggered by web-hooks. In case web-hooks are not functioning, you can restart the application using following links.

Prod: https://paas.cern.ch/k8s/ns/alcaval/buildconfigs/alcaval \
Dev: https://paas.cern.ch/k8s/ns/alcaval-dev/buildconfigs/alcaval-dev \
Click on _Actions_ -> _Start Build_ to restart the build manually.