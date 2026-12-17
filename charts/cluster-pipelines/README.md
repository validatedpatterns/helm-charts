# cluster-pipelines

![Version: 0.0.26](https://img.shields.io/badge/Version-0.0.26-informational?style=flat-square)

A Helm chart that deploys cluster provisioning pipelines

This chart is used to serve as the template for Validated Patterns Charts

## Notable changes

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| awsCliImage | string | `"amazon/aws-cli:latest"` |  |
| clusterGroup | object | `{}` |  |
| externalSecrets.awsCreds.key | string | `"secret/data/hub/aws"` |  |
| externalSecrets.azureCreds.key | string | `"secret/data/hub/azure"` |  |
| externalSecrets.gcpCreds.key | string | `"secret/data/hub/gcp"` |  |
| externalSecrets.pullSecret.key | string | `"pushsecrets/global-pull-secret"` |  |
| externalSecrets.secretStore.kind | string | `"ClusterSecretStore"` |  |
| externalSecrets.secretStore.name | string | `"vault-backend"` |  |
| global.hubClusterDomain | string | `"apps.hcp.aws.validatedpatterns.io"` |  |
| hcpImage | string | `"image-registry.openshift-image-registry.svc:5000/cluster-provisioning/hcp-cli:latest"` |  |
| hive.defaultControlPlaneReplicas | string | `"3"` |  |
| hive.defaultWorkerReplicas | string | `"3"` |  |
| hypershift.baseDomain | string | `""` |  |
| hypershift.defaultInstanceType | string | `"m5.xlarge"` |  |
| hypershift.defaultReplicas | int | `2` |  |
| hypershift.hostedClusterNamespace | string | `"clusters"` |  |
| klusterletAddon | object | `{}` |  |
| pipelineNamespace | string | `"cluster-provisioning"` |  |
| qeCIPipelines.defaults.ciBucket | string | `"vp-qe-ci-badges"` |  |
| qeCIPipelines.defaults.flavors.hosted.clusterGroup | string | `"hub"` |  |
| qeCIPipelines.defaults.flavors.hosted.platforms[0] | string | `"aws"` |  |
| qeCIPipelines.defaults.flavors.multi.clusterGroup | string | `"hub"` |  |
| qeCIPipelines.defaults.flavors.single.clusterGroup | string | `"hub"` |  |
| qeCIPipelines.defaults.hcpARN | string | `"arn:aws:iam::296267305927:role/hypershift_cli_role"` |  |
| qeCIPipelines.defaults.mustGatherBucket | string | `"vp-qe-ci-must-gathers"` |  |
| qeCIPipelines.defaults.mustGatherImg | string | `"quay.io/validatedpatterns/must-gather"` |  |
| qeCIPipelines.defaults.namespace | string | `"vp-qe-ci"` |  |
| qeCIPipelines.defaults.networking.clusterNetwork[0].cidr | string | `"10.128.0.0/14"` |  |
| qeCIPipelines.defaults.networking.clusterNetwork[0].hostPrefix | int | `23` |  |
| qeCIPipelines.defaults.networking.machineNetwork[0].cidr | string | `"10.0.0.0/16"` |  |
| qeCIPipelines.defaults.networking.networkType | string | `"OVNKubernetes"` |  |
| qeCIPipelines.defaults.networking.serviceNetwork[0] | string | `"172.30.0.0/16"` |  |
| qeCIPipelines.defaults.ocp_versions[0] | string | `"4.20"` |  |
| qeCIPipelines.defaults.ocp_versions[1] | string | `"4.21"` |  |
| qeCIPipelines.defaults.ocp_versions[2] | string | `"4.22"` |  |
| qeCIPipelines.defaults.ocp_versions[3] | string | `"5.0"` |  |
| qeCIPipelines.defaults.platforms.aws.baseDomain | string | `"aws.validatedpatterns.io"` |  |
| qeCIPipelines.defaults.platforms.aws.computeNodeIAMRole | string | `"vp-ocp-Worker-Role"` |  |
| qeCIPipelines.defaults.platforms.aws.controlPlaneIAMRole | string | `"vp-ocp-ControlPlane-Role"` |  |
| qeCIPipelines.defaults.platforms.aws.credentialName | string | `"qe-ci-aws-creds"` |  |
| qeCIPipelines.defaults.platforms.aws.region | string | `"us-east-2"` |  |
| qeCIPipelines.defaults.platforms.azure.baseDomain | string | `"azure.validatedpatterns.io"` |  |
| qeCIPipelines.defaults.platforms.azure.baseDomainResourceGroup | string | `"os4-common"` |  |
| qeCIPipelines.defaults.platforms.azure.credentialName | string | `"qe-ci-azure-creds"` |  |
| qeCIPipelines.defaults.platforms.azure.region | string | `"westus3"` |  |
| qeCIPipelines.defaults.platforms.gcp.baseDomain | string | `"gcp.validatedpatterns.io"` |  |
| qeCIPipelines.defaults.platforms.gcp.credentialName | string | `"qe-ci-gcp-creds"` |  |
| qeCIPipelines.defaults.platforms.gcp.projectId | string | `"rh-patterns"` |  |
| qeCIPipelines.defaults.platforms.gcp.region | string | `"us-central1"` |  |
| qeCIPipelines.defaults.provisionTaskTimeout | string | `"2h0m0s"` |  |
| qeCIPipelines.defaults.utilityContainerImg | string | `"quay.io/validatedpatterns/utility-container"` |  |
| qeCIPipelines.patterns.ansible-edge.flavors.single | object | `{}` |  |
| qeCIPipelines.patterns.ansible-edge.platforms.aws | object | `{}` |  |
| qeCIPipelines.patterns.ansible-edge.platforms.azure | object | `{}` |  |
| qeCIPipelines.patterns.ansible-edge.repo | string | `"https://github.com/validatedpatterns/ansible-edge-gitops.git"` |  |
| qeCIPipelines.patterns.ansible-edge.secrets[0] | string | `"aeg-secret-values-file"` |  |
| qeCIPipelines.patterns.ansible-edge.secrets[1] | string | `"aeg-aap-manifest-file"` |  |
| qeCIPipelines.patterns.ansible-edge.secrets[2] | string | `"aeg-aap-ssh-file"` |  |
| qeCIPipelines.patterns.hypershift.extraHelmOpts | string | `"--set global.hypershift.createBucket=false,global.hypershift.oidc.region=us-west-2,global.hypershift.oidc.bucketName=hypershift-vp-ci"` |  |
| qeCIPipelines.patterns.hypershift.flavors.hosted.clusterGroup | string | `"staging"` |  |
| qeCIPipelines.patterns.hypershift.flavors.single.clusterGroup | string | `"staging"` |  |
| qeCIPipelines.patterns.hypershift.repo | string | `"https://github.com/validatedpatterns-sandbox/hypershift"` |  |
| qeCIPipelines.patterns.hypershift.secrets[0] | string | `"hypershift-secret-values-file"` |  |
| qeCIPipelines.patterns.hypershift.secrets[1] | string | `"hypershift-aws-credentials-file"` |  |
| qeCIPipelines.patterns.layered-zero.extraHelmOpts | string | `"--set global.extraValueFiles[0]=/overrides/values-ci.yaml"` |  |
| qeCIPipelines.patterns.layered-zero.flavors.single | object | `{}` |  |
| qeCIPipelines.patterns.layered-zero.repo | string | `"https://github.com/darkdoc/layered-zero-trust.git"` |  |
| qeCIPipelines.patterns.layered-zero.revision | string | `"pipeline_test"` |  |
| qeCIPipelines.patterns.maas-quickstart.flavors.single.clusterGroup | string | `"prod"` |  |
| qeCIPipelines.patterns.maas-quickstart.ocp_versions[0] | string | `"4.22"` |  |
| qeCIPipelines.patterns.maas-quickstart.ocp_versions[1] | string | `"5.0"` |  |
| qeCIPipelines.patterns.maas-quickstart.platforms.aws | object | `{}` |  |
| qeCIPipelines.patterns.maas-quickstart.repo | string | `"https://github.com/validatedpatterns-sandbox/ai-quickstart-maas-code-assistant.git"` |  |
| qeCIPipelines.patterns.maas-quickstart.secrets[0] | string | `"maas-quickstart-secret-values-file"` |  |
| qeCIPipelines.patterns.mcg.flavors.hosted.clusterGroup | string | `"standalone"` |  |
| qeCIPipelines.patterns.mcg.flavors.multi | object | `{}` |  |
| qeCIPipelines.patterns.mcg.flavors.single.clusterGroup | string | `"standalone"` |  |
| qeCIPipelines.patterns.mcg.repo | string | `"https://github.com/validatedpatterns/multicloud-gitops.git"` |  |
| qeCIPipelines.patterns.rag-llm-gitops.flavors.single.clusterGroup | string | `"ci"` |  |
| qeCIPipelines.patterns.rag-llm-gitops.ocp_versions[0] | string | `"4.22"` |  |
| qeCIPipelines.patterns.rag-llm-gitops.ocp_versions[1] | string | `"5.0"` |  |
| qeCIPipelines.patterns.rag-llm-gitops.platforms.aws | object | `{}` |  |
| qeCIPipelines.patterns.rag-llm-gitops.platforms.azure | object | `{}` |  |
| qeCIPipelines.patterns.rag-llm-gitops.repo | string | `"https://github.com/validatedpatterns/rag-llm-gitops.git"` |  |
| qeCIPipelines.patterns.rag-quickstart.flavors.single.clusterGroup | string | `"prod"` |  |
| qeCIPipelines.patterns.rag-quickstart.ocp_versions[0] | string | `"4.22"` |  |
| qeCIPipelines.patterns.rag-quickstart.ocp_versions[1] | string | `"5.0"` |  |
| qeCIPipelines.patterns.rag-quickstart.platforms.aws | object | `{}` |  |
| qeCIPipelines.patterns.rag-quickstart.repo | string | `"https://github.com/validatedpatterns-sandbox/ai-quickstart-rag.git"` |  |
| qeCIPipelines.patterns.rag-quickstart.secrets[0] | string | `"rag-quickstart-secret-values-file"` |  |
| qeCIPipelines.patterns.ramen.flavors.multi-dr.clusterGroup | string | `"odf"` |  |
| qeCIPipelines.patterns.ramen.networking.hub.clusterHostPrefix | int | `23` |  |
| qeCIPipelines.patterns.ramen.networking.hub.clusterNetworkCidr | string | `"10.128.0.0/14"` |  |
| qeCIPipelines.patterns.ramen.networking.hub.machineNetworkCidr | string | `"10.0.0.0/16"` |  |
| qeCIPipelines.patterns.ramen.networking.hub.serviceNetworkCidr | string | `"172.30.0.0/16"` |  |
| qeCIPipelines.patterns.ramen.networking.spokePrimary.clusterHostPrefix | int | `23` |  |
| qeCIPipelines.patterns.ramen.networking.spokePrimary.clusterNetworkCidr | string | `"10.132.0.0/14"` |  |
| qeCIPipelines.patterns.ramen.networking.spokePrimary.machineNetworkCidr | string | `"10.1.0.0/16"` |  |
| qeCIPipelines.patterns.ramen.networking.spokePrimary.serviceNetworkCidr | string | `"172.31.0.0/16"` |  |
| qeCIPipelines.patterns.ramen.networking.spokeSecondary.clusterHostPrefix | int | `23` |  |
| qeCIPipelines.patterns.ramen.networking.spokeSecondary.clusterNetworkCidr | string | `"10.136.0.0/14"` |  |
| qeCIPipelines.patterns.ramen.networking.spokeSecondary.machineNetworkCidr | string | `"10.2.0.0/16"` |  |
| qeCIPipelines.patterns.ramen.networking.spokeSecondary.serviceNetworkCidr | string | `"172.32.0.0/16"` |  |
| qeCIPipelines.patterns.ramen.platforms.aws.spokePrimaryRegion | string | `"us-west-1"` |  |
| qeCIPipelines.patterns.ramen.platforms.aws.spokeSecondaryRegion | string | `"us-east-2"` |  |
| qeCIPipelines.patterns.ramen.repo | string | `"https://github.com/validatedpatterns/ramendr-starter-kit.git"` |  |
| qeCIPipelines.patterns.ramen.secrets[0] | string | `"ramendr-secret-values-file"` |  |
| qeCIPipelines.patterns.secure-agent-workspace.extraHelmOpts | string | `"--set global.extraValueFiles[0]=/values-ci.yaml"` |  |
| qeCIPipelines.patterns.secure-agent-workspace.flavors.single.clusterGroup | string | `"prod"` |  |
| qeCIPipelines.patterns.secure-agent-workspace.ocp_versions[0] | string | `"4.22"` |  |
| qeCIPipelines.patterns.secure-agent-workspace.ocp_versions[1] | string | `"5.0"` |  |
| qeCIPipelines.patterns.secure-agent-workspace.platforms.aws | object | `{}` |  |
| qeCIPipelines.patterns.secure-agent-workspace.repo | string | `"https://github.com/validatedpatterns-sandbox/secure-agent-workspace.git"` |  |
| qeCIPipelines.patterns.secure-agent-workspace.secrets[0] | string | `"saw-secret-values-file"` |  |
| qeCIPipelines.patterns.travelops.flavors.hosted | object | `{}` |  |
| qeCIPipelines.patterns.travelops.flavors.single | object | `{}` |  |
| qeCIPipelines.patterns.travelops.repo | string | `"https://github.com/validatedpatterns/travelops.git"` |  |
| qeCIPipelines.patternsOperator.baseUploadRegistry | string | `"quay.io/validatedpatterns/vp-qe-ci"` |  |
| qeCIPipelines.patternsOperator.imageExpiry | string | `"24h"` |  |
| qeCIPipelines.patternsOperator.ocp_versions[0] | string | `"4.20"` |  |
| qeCIPipelines.patternsOperator.ocp_versions[1] | string | `"4.21"` |  |
| qeCIPipelines.patternsOperator.ocp_versions[2] | string | `"4.22"` |  |
| qeCIPipelines.patternsOperator.ocp_versions[3] | string | `"5.0"` |  |
| qeCIPipelines.patternsOperator.operatorRepo | string | `"https://github.com/validatedpatterns/patterns-operator"` |  |
| qeCIPipelines.patternsOperator.operatorRepoRevision | string | `"main"` |  |
| qeCIPipelines.patternsOperator.patternRepo | string | `"https://github.com/validatedpatterns/multicloud-gitops.git"` |  |
| qeCIPipelines.patternsOperator.patternRepoRevision | string | `"main"` |  |
| qeCIPipelines.patternsOperator.upgradeTimeout | string | `"10m"` |  |
| qeCIPipelines.scheduleDefaults.concurrencyPolicy | string | `"Forbid"` |  |
| qeCIPipelines.scheduleDefaults.failedJobsHistoryLimit | int | `3` |  |
| qeCIPipelines.scheduleDefaults.finallyTimeout | string | `"30m"` |  |
| qeCIPipelines.scheduleDefaults.successfulJobsHistoryLimit | int | `3` |  |
| qeCIPipelines.scheduleDefaults.suspend | bool | `false` |  |
| qeCIPipelines.scheduleDefaults.taskTimeout | string | `"2h"` |  |
| qeCIPipelines.scheduleDefaults.timeout | string | `"3h"` |  |
| qeCIPipelines.scheduleDefaults.workspaceStorage | string | `"1Gi"` |  |
| qeCIPipelines.schedules[0].cron | string | `"0 5 * * 4"` |  |
| qeCIPipelines.schedules[0].pipeline | string | `"mcg-aws-5-0-multi"` |  |
| qeCIPipelines.schedules[10].cron | string | `"0 10 * * 4"` |  |
| qeCIPipelines.schedules[10].pipeline | string | `"mcg-aws-4-21-hosted"` |  |
| qeCIPipelines.schedules[11].cron | string | `"0 10 * * 4"` |  |
| qeCIPipelines.schedules[11].pipeline | string | `"mcg-aws-4-22-hosted"` |  |
| qeCIPipelines.schedules[12].cron | string | `"0 6 * * 5"` |  |
| qeCIPipelines.schedules[12].pipeline | string | `"ansible-edge-aws-4-20-single"` |  |
| qeCIPipelines.schedules[13].cron | string | `"0 6 * * 5"` |  |
| qeCIPipelines.schedules[13].pipeline | string | `"ansible-edge-aws-4-21-single"` |  |
| qeCIPipelines.schedules[14].cron | string | `"0 7 * * 5"` |  |
| qeCIPipelines.schedules[14].pipeline | string | `"ansible-edge-aws-4-22-single"` |  |
| qeCIPipelines.schedules[15].cron | string | `"0 7 * * 5"` |  |
| qeCIPipelines.schedules[15].pipeline | string | `"ansible-edge-aws-5-0-single"` |  |
| qeCIPipelines.schedules[16].cron | string | `"0 8 * * 4"` |  |
| qeCIPipelines.schedules[16].pipeline | string | `"travelops-aws-4-20-single"` |  |
| qeCIPipelines.schedules[17].cron | string | `"0 8 * * 4"` |  |
| qeCIPipelines.schedules[17].pipeline | string | `"travelops-aws-4-21-single"` |  |
| qeCIPipelines.schedules[18].cron | string | `"0 9 * * 4"` |  |
| qeCIPipelines.schedules[18].pipeline | string | `"travelops-aws-4-22-single"` |  |
| qeCIPipelines.schedules[19].cron | string | `"0 9 * * 4"` |  |
| qeCIPipelines.schedules[19].pipeline | string | `"travelops-aws-5-0-single"` |  |
| qeCIPipelines.schedules[1].cron | string | `"0 6 * * 4"` |  |
| qeCIPipelines.schedules[1].pipeline | string | `"mcg-aws-4-22-multi"` |  |
| qeCIPipelines.schedules[20].cron | string | `"0 8 * * 4"` |  |
| qeCIPipelines.schedules[20].pipeline | string | `"hypershift-aws-4-20-single"` |  |
| qeCIPipelines.schedules[21].cron | string | `"0 8 * * 4"` |  |
| qeCIPipelines.schedules[21].pipeline | string | `"hypershift-aws-4-21-single"` |  |
| qeCIPipelines.schedules[22].cron | string | `"0 9 * * 4"` |  |
| qeCIPipelines.schedules[22].pipeline | string | `"hypershift-aws-4-22-single"` |  |
| qeCIPipelines.schedules[23].cron | string | `"0 9 * * 4"` |  |
| qeCIPipelines.schedules[23].pipeline | string | `"hypershift-aws-5-0-single"` |  |
| qeCIPipelines.schedules[24].cron | string | `"0 6 * * 3"` |  |
| qeCIPipelines.schedules[24].pipeline | string | `"ramen-aws-4-20-multi-dr"` |  |
| qeCIPipelines.schedules[25].cron | string | `"0 9 * * 3"` |  |
| qeCIPipelines.schedules[25].pipeline | string | `"ramen-aws-4-21-multi-dr"` |  |
| qeCIPipelines.schedules[26].cron | string | `"0 12 * * 3"` |  |
| qeCIPipelines.schedules[26].pipeline | string | `"ramen-aws-4-22-multi-dr"` |  |
| qeCIPipelines.schedules[27].cron | string | `"0 15 * * 3"` |  |
| qeCIPipelines.schedules[27].pipeline | string | `"ramen-aws-5-0-multi-dr"` |  |
| qeCIPipelines.schedules[28].cron | string | `"0 15 * * 3"` |  |
| qeCIPipelines.schedules[28].pipeline | string | `"rag-llm-gitops-aws-4-22-single"` |  |
| qeCIPipelines.schedules[29].cron | string | `"0 15 * * 3"` |  |
| qeCIPipelines.schedules[29].pipeline | string | `"rag-llm-gitops-azure-4-22-single"` |  |
| qeCIPipelines.schedules[2].cron | string | `"0 6 * * 4"` |  |
| qeCIPipelines.schedules[2].pipeline | string | `"mcg-aws-4-21-multi"` |  |
| qeCIPipelines.schedules[30].cron | string | `"0 18 * * 3"` |  |
| qeCIPipelines.schedules[30].pipeline | string | `"rag-llm-gitops-aws-5-0-single"` |  |
| qeCIPipelines.schedules[31].cron | string | `"0 18 * * 3"` |  |
| qeCIPipelines.schedules[31].pipeline | string | `"rag-llm-gitops-azure-5-0-single"` |  |
| qeCIPipelines.schedules[32].cron | string | `"0 18 * * 4"` |  |
| qeCIPipelines.schedules[32].pipeline | string | `"rag-quickstart-aws-4-22-single"` |  |
| qeCIPipelines.schedules[33].cron | string | `"0 18 * * 4"` |  |
| qeCIPipelines.schedules[33].pipeline | string | `"rag-quickstart-aws-5-0-single"` |  |
| qeCIPipelines.schedules[34].cron | string | `"0 18 * * 5"` |  |
| qeCIPipelines.schedules[34].pipeline | string | `"maas-quickstart-aws-4-22-single"` |  |
| qeCIPipelines.schedules[35].cron | string | `"0 18 * * 5"` |  |
| qeCIPipelines.schedules[35].pipeline | string | `"maas-quickstart-aws-5-0-single"` |  |
| qeCIPipelines.schedules[36].cron | string | `"0 15 * * 2"` |  |
| qeCIPipelines.schedules[36].pipeline | string | `"secure-agent-workspace-aws-4-22-single"` |  |
| qeCIPipelines.schedules[37].cron | string | `"0 15 * * 2"` |  |
| qeCIPipelines.schedules[37].pipeline | string | `"secure-agent-workspace-aws-5-0-single"` |  |
| qeCIPipelines.schedules[3].cron | string | `"0 7 * * 4"` |  |
| qeCIPipelines.schedules[3].pipeline | string | `"mcg-azure-4-20-multi"` |  |
| qeCIPipelines.schedules[4].cron | string | `"0 7 * * 4"` |  |
| qeCIPipelines.schedules[4].pipeline | string | `"mcg-gcp-4-21-multi"` |  |
| qeCIPipelines.schedules[5].cron | string | `"0 8 * * 4"` |  |
| qeCIPipelines.schedules[5].pipeline | string | `"mcg-aws-4-20-single"` |  |
| qeCIPipelines.schedules[6].cron | string | `"0 8 * * 4"` |  |
| qeCIPipelines.schedules[6].pipeline | string | `"mcg-aws-4-21-single"` |  |
| qeCIPipelines.schedules[7].cron | string | `"0 9 * * 4"` |  |
| qeCIPipelines.schedules[7].pipeline | string | `"mcg-aws-4-22-single"` |  |
| qeCIPipelines.schedules[8].cron | string | `"0 9 * * 4"` |  |
| qeCIPipelines.schedules[8].pipeline | string | `"mcg-aws-5-0-single"` |  |
| qeCIPipelines.schedules[9].cron | string | `"0 9 * * 4"` |  |
| qeCIPipelines.schedules[9].pipeline | string | `"mcg-aws-4-20-hosted"` |  |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `"provisioner"` |  |
| serviceAccount.namespace | string | `"cluster-provisioning"` |  |
| toolsImage | string | `"image-registry.openshift-image-registry.svc:5000/openshift/tools"` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.15.1](https://github.com/norwoodj/helm-docs/releases/v1.15.1)
