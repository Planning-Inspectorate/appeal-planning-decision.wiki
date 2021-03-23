[direnv](https://direnv.net/) is a fabulous tool for managing environment variables locally. This is my `.envrc` file that lives in the root of the project.

> **IMPORTANT** never commit an `.envrc` file - it is likely to contain credentials to services.

```bash
# Anything with xxx is a secret that you will need to acquire yourself

# PINS
export ARM_CLIENT_ID=xxx
export ARM_CLIENT_SECRET=xxx
export ARM_SUBSCRIPTION_ID=xxx
export ARM_TENANT_ID=xxx
export AZURE_ACPHZN_PROD_SUBSCRIPTION_ID=cbd9712b-34c8-4c94-9633-37ffc0f54f9d

export GITHUB_TOKEN=xxx

export FLUX_FORWARD_NAMESPACE=flux
export KUBECONFIG=$(pwd)/.kubeconfig

# Terraform variables
export TF_VERSION=0.14.0

export TF_VAR_github_token=${GITHUB_TOKEN}

commonOutput=$(cd ./infrastructure/common && terraform output -json)
(cd ./infrastructure/environments && terraform output -json > /tmp/env_output.json)

get_tf_common_output() {
  echo ${commonOutput} | jq -r --arg key "${1}" '.[$key].value'
}

get_tf_env_output() {
  cat /tmp/env_output.json | jq -r --arg key "${1}" '.[$key].value'
}

get_tf_env_output kubeconfig > "${KUBECONFIG}"

export TF_VAR_container_registry_name=$(get_tf_common_output containers_name)
export TF_VAR_container_registry_rg_name=$(get_tf_common_output containers_rg_name)
export TF_VAR_pins_key_vault_subscription_id="cbd9712b-34c8-4c94-9633-37ffc0f54f9d"
export TF_VAR_pins_key_vault="/subscriptions/cbd9712b-34c8-4c94-9633-37ffc0f54f9d/resourceGroups/ODT-KEY-VAULT/providers/Microsoft.KeyVault/vaults/odtkeyvault"

export TF_VAR_mongodb_allow_team_data_access=true

export TF_VAR_horizon_enabled=false # Set to true if doing Horizon development
export TF_VAR_horizon_gateway_subnets_secret="horizon-gateway-subnets-preprod"
export TF_VAR_horizon_gateway_ip_secret="horizon-gateway-ip-preprod"
export TF_VAR_horizon_shared_key_secret="horizon-gateway-shared-key-preprod"
export TF_VAR_network_subnet_range="10.33.0.0/16" # This is unique to your cluster - get value from PINS

# k8s setup variables
export CLUSTER=$(cd ./infrastructure/environments && terraform workspace show)
export CLUSTER_LB_IP_ADDRESS=$(get_tf_env_output kube_load_balancer_ip)
export CLUSTER_LB_IP_RG=$(get_tf_env_output kube_load_balancer_rg)
export CLUSTER_LB_IP_NAME=$(get_tf_env_output kube_load_balancer_domain_label)
export DEPLOY_NAMESPACE=app-${CLUSTER}
export DOCKER_PASSWORD=$(get_tf_common_output containers_password)
export DOCKER_SERVER=$(get_tf_common_output containers_server)
export DOCKER_USERNAME=$(get_tf_common_output containers_username)
export GROUP_ADMIN_ID=$(get_tf_env_output group_admin_id)
export GROUP_USER_ID=$(get_tf_env_output group_user_id)
export EMAIL_ADDRESS=devops@foundry4.com
export KEY_VAULT_NAME=$(get_tf_env_output key_vault_name)
export KEY_VAULT_SECRETS=$(get_tf_env_output key_vault_secrets | base64 -w 0)
export REPO_API_URL=https://api.github.com
export REPO_DOMAIN=github.com
export REPO_TOKEN=${GITHUB_TOKEN}
export RELEASE_BRANCH=master
export REPO_URL=Planning-Inspectorate/appeal-planning-decision
```