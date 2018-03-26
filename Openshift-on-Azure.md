
Create a admin_azure user for the node on which az cli will be installed. Add it to group wheel so as to grant sudo access

Copy the id_rsa from the node which was used to create all the azure VMs as they only have access via ssh keys, to the haproxy VM from which ansible is to be run.

```
[root@ovs-10 ~]# userdel admin_azure
[root@ovs-10 ~]# useradd -d admin_azure -p tigris -G wheel
useradd: invalid home directory 'admin_azure'
[root@ovs-10 ~]# useradd admin_azure -p tigris -G wheel
useradd: cannot create directory /home/admin_azure
[root@ovs-10 ~]# ls -la /home/
total 8
drwxr-xr-x.  3 root root    0 Mar 23 13:28 .
dr-xr-xr-x. 18 root root  241 Mar 23 13:01 ..
drwxr-xr-x. 12 2094  500 8192 Mar 23 12:57 mvdcdev44
[root@ovs-10 ~]# 
[root@ovs-10 ~]# 
[root@ovs-10 ~]# userdel admin_azure
[root@ovs-10 ~]# 
[root@ovs-10 ~]# 
[root@ovs-10 ~]# 
[root@ovs-10 ~]# useradd -d /mvdcdev44/ admin_azure -p tigris -G wheel
useradd: warning: the home directory already exists.
Not copying any file from skel directory into it.
Creating mailbox file: File exists
[root@ovs-10 ~]# su - admin_azure
-bash-4.2$ az

Welcome to Azure CLI!
---------------------
Use `az -h` to see available commands or go to https://aka.ms/cli.

Telemetry
---------
The Azure CLI collects usage data in order to improve your experience.
The data is anonymous and does not include commandline argument values.
The data is collected by Microsoft.

You can change your telemetry settings with `az configure`.


     /\
    /  \    _____   _ _  ___ _
   / /\ \  |_  / | | | \'__/ _\
  / ____ \  / /| |_| | | |  __/
 /_/    \_\/___|\__,_|_|  \___|


Welcome to the cool new Azure CLI!

Here are the base commands:

    account          : Manage Azure subscription information.
    acr              : Manage Azure Container Registries.
    acs              : Manage Azure Container Services.
    ad               : Manage Azure Active Directory Graph entities needed for Role Based Access
                       Control.
    advisor          : Manage Azure Advisor.
    aks              : Manage Azure Kubernetes Services.
    appservice       : Manage App Service plans.
    backup           : Commands to manage Azure Backups.
    batch            : Manage Azure Batch.
    batchai          : Batch AI.
    billing          : Manage Azure Billing.
    cdn              : Manage Azure Content Delivery Networks (CDNs).
    cloud            : Manage registered Azure clouds.
    cognitiveservices: Manage Azure Cognitive Services accounts.
    configure        : Display and manage the Azure CLI 2.0 configuration. This command is
                       interactive.
    consumption      : Manage consumption of Azure resources.
    container        : (PREVIEW) Manage Azure Container Instances.
    cosmosdb         : Manage Azure Cosmos DB database accounts.
    disk             : Manage Azure Managed Disks.
    dla              : (PREVIEW) Manage Data Lake Analytics accounts, jobs, and catalogs.
    dls              : (PREVIEW) Manage Data Lake Store accounts and filesystems.
    eventgrid        : Manage Azure Event Grid topics and subscriptions.
    eventhubs        : Manage Azure Event Hubs namespaces, eventhubs, consumergroups and geo
                       recovery configurations - Alias.
    extension        : Manage and update CLI extensions.
    feature          : Manage resource provider features.
    feedback         : Loving or hating the CLI?  Let us know!
    find             : Find Azure CLI commands.
    functionapp      : Manage function apps.
    group            : Manage resource groups and template deployments.
    identity         : Managed Service Identities.
    image            : Manage custom virtual machine images.
    interactive      : Start interactive mode.
    iot              : (PREVIEW) Manage Internet of Things (IoT) assets.
    keyvault         : Safeguard and maintain control of keys, secrets, and certificates.
    lab              : Manage Azure DevTest Labs.
    lock             : Manage Azure locks.
    login            : Log in to Azure.
    logout           : Log out to remove access to Azure subscriptions.
    managedapp       : Manage template solutions provided and maintained by Independent Software
                       Vendors (ISVs).
    monitor          : Manage the Azure Monitor Service.
    mysql            : Manage Azure Database for MySQL servers.
    network          : Manage Azure Network resources.
    policy           : Manage resource policies.
    postgres         : Manage Azure Database for PostgreSQL servers.
    provider         : Manage resource providers.
    redis            : Access to a secure, dedicated Redis cache for your Azure applications.
    reservations     : Manage Azure Reservations.
    resource         : Manage Azure resources.
    role             : Manage user roles for access control with Azure Active Directory and service
                       principals.
    servicebus       : Manage Azure Service Bus namespaces, queues, topics, subscriptions, rules and
                       geo-disaster recovery configuration alias.
    sf               : Manage and administer Azure Service Fabric clusters.
    snapshot         : Manage point-in-time copies of managed disks, native blobs, or other
                       snapshots.
    sql              : Manage Azure SQL Databases and Data Warehouses.
    storage          : Manage Azure Cloud Storage resources.
    tag              : Manage resource tags.
    vm               : Provision Linux or Windows virtual machines.
    vmss             : Manage groupings of virtual machines in an Azure Virtual Machine Scale Set
                       (VMSS).
    webapp           : Manage web apps.
-bash-4.2$ exit
logout
[root@ovs-10 ~]# usermod -aG wheel admin_azure
[root@ovs-10 ~]# su - admin_azure
Last login: Fri Mar 23 13:29:28 PDT 2018 on pts/0
-bash-4.2$ 
-bash-4.2$ 
-bash-4.2$ az vm create --resource-group TestRG1 --name master-1  --image RedHat:RHEL:7-RAW:7.4.2018010506 --size Standard_B2ms --generate-ssh-keys
Please run 'az login' to setup account.
-bash-4.2$ az login


[root@haproxy openshift-ansible]# chmod 400 ~/.ssh/id_rsa_ovs_1


https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-vnet-vnet-cli#samesub

[admin_azure@ovs-1 ~]$ az group create -n openshift_cluster  -l westus
{
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster",
  "location": "westus",
  "managedBy": null,
  "name": "openshift_cluster",
  "properties": {
    "provisioningState": "Succeeded"
  },
  "tags": null
}
[admin_azure@ovs-1 ~]$ az network vnet create -n TestVNet4 -g openshift_cluster --address-prefix 10.41.0.0/16 -l westus --subnet-name FrontEnd --subnet-prefix 10.41.0.0/24
{
  "newVNet": {
    "addressSpace": {
      "addressPrefixes": [
        "10.41.0.0/16"
      ]
    },
    "dhcpOptions": {
      "dnsServers": []
    },
    "enableDdosProtection": false,
    "enableVmProtection": false,
    "etag": "W/\"3c80b9ad-945c-4418-9a5a-0767568faeab\"",
    "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworks/TestVNet4",
    "location": "westus",
    "name": "TestVNet4",
    "provisioningState": "Succeeded",
    "resourceGroup": "openshift_cluster",
    "resourceGuid": "959b8894-b347-4e58-a785-54ec3f138d45",
    "subnets": [
      {
        "addressPrefix": "10.41.0.0/24",
        "etag": "W/\"3c80b9ad-945c-4418-9a5a-0767568faeab\"",
        "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworks/TestVNet4/subnets/FrontEnd",
        "ipConfigurations": null,
        "name": "FrontEnd",
        "networkSecurityGroup": null,
        "provisioningState": "Succeeded",
        "resourceGroup": "openshift_cluster",
        "resourceNavigationLinks": null,
        "routeTable": null,
        "serviceEndpoints": null
      }
    ],
    "tags": {},
    "type": "Microsoft.Network/virtualNetworks",
    "virtualNetworkPeerings": []
  }
}

[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ az network vnet update -n TestVNet4 --address-prefixes 10.41.0.0/16 10.42.0.0/16 -g openshift_cluster
{
  "addressSpace": {
    "addressPrefixes": [
      "10.41.0.0/16",
      "10.42.0.0/16"
    ]
  },
  "dhcpOptions": {
    "dnsServers": []
  },
  "enableDdosProtection": false,
  "enableVmProtection": false,
  "etag": "W/\"db42c470-5b92-44d3-aeb5-fd9f4541a918\"",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworks/TestVNet4",
  "location": "westus",
  "name": "TestVNet4",
  "provisioningState": "Succeeded",
  "resourceGroup": "openshift_cluster",
  "resourceGuid": "959b8894-b347-4e58-a785-54ec3f138d45",
  "subnets": [
    {
      "addressPrefix": "10.41.0.0/24",
      "etag": "W/\"db42c470-5b92-44d3-aeb5-fd9f4541a918\"",
      "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworks/TestVNet4/subnets/FrontEnd",
      "ipConfigurations": null,
      "name": "FrontEnd",
      "networkSecurityGroup": null,
      "provisioningState": "Succeeded",
      "resourceGroup": "openshift_cluster",
      "resourceNavigationLinks": null,
      "routeTable": null,
      "serviceEndpoints": null
    }
  ],
  "tags": {},
  "type": "Microsoft.Network/virtualNetworks",
  "virtualNetworkPeerings": []
}
[admin_azure@ovs-1 ~]$ az network vnet subnet create --vnet-name TestVNet4 -n BackEnd -g openshift_cluster --address-prefix 10.42.0.0/24 {
  "addressPrefix": "10.42.0.0/24",
  "etag": "W/\"c4bfafaa-0a09-492e-b0b0-b383ddc120cc\"",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworks/TestVNet4/subnets/BackEnd",
  "ipConfigurations": null,
  "name": "BackEnd",
  "networkSecurityGroup": null,
  "provisioningState": "Succeeded",
  "resourceGroup": "openshift_cluster",
  "resourceNavigationLinks": null,
  "routeTable": null,
  "serviceEndpoints": null
}
[admin_azure@ovs-1 ~]$ az network vnet subnet create --vnet-name TestVNet4 -n GatewaySubnet -g openshift_cluster --address-prefix 10.42.255.0/27
{
  "addressPrefix": "10.42.255.0/27",
  "etag": "W/\"0ba8d1ff-248d-4ec2-bc76-3e4059138166\"",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworks/TestVNet4/subnets/GatewaySubnet",
  "ipConfigurations": null,
  "name": "GatewaySubnet",
  "networkSecurityGroup": null,
  "provisioningState": "Succeeded",
  "resourceGroup": "openshift_cluster",
  "resourceNavigationLinks": null,
  "routeTable": null,
  "serviceEndpoints": null
}
[admin_azure@ovs-1 ~]$ az network public-ip create -n VNet4GWIP -g openshift_cluster --allocation-method Dynamic
{
  "publicIp": {
    "dnsSettings": null,
    "etag": "W/\"b9c015d3-96f1-448c-9b01-de564c5d6ee6\"",
    "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/publicIPAddresses/VNet4GWIP",
    "idleTimeoutInMinutes": 4,
    "ipAddress": null,
    "ipConfiguration": null,
    "ipTags": [],
    "location": "westus",
    "name": "VNet4GWIP",
    "provisioningState": "Succeeded",
    "publicIpAddressVersion": "IPv4",
    "publicIpAllocationMethod": "Dynamic",
    "resourceGroup": "openshift_cluster",
    "resourceGuid": "072bfe7c-4a5a-4ee7-bd49-ad5b83e442b7",
    "sku": {
      "name": "Basic"
    },
    "tags": null,
    "type": "Microsoft.Network/publicIPAddresses",
    "zones": null
  }
}
[admin_azure@ovs-1 ~]$ az network vnet-gateway create -n VNet4GW -l westus --public-ip-address VNet4GWIP -g openshift_cluster --vnet TestVNet4 --gateway-type Vpn --sku VpnGw1 --vpn-type RouteBased --no-wait
[admin_azure@ovs-1 ~]$ az network vnet-gateway show -n VNet1GW -g openshift_cluster_2
{
  "activeActive": false,
  "bgpSettings": null,
  "enableBgp": false,
  "etag": "W/\"ccb66e8a-5046-4e94-abd7-ce5d1359df76\"",
  "gatewayDefaultSite": null,
  "gatewayType": "Vpn",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW",
  "ipConfigurations": [
    {
      "etag": "W/\"ccb66e8a-5046-4e94-abd7-ce5d1359df76\"",
      "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW/ipConfigurations/vnetGatewayConfig0",
      "name": "vnetGatewayConfig0",
      "privateIpAllocationMethod": "Dynamic",
      "provisioningState": "Updating",
      "publicIpAddress": {
        "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/publicIPAddresses/VNet1GWIP",
        "resourceGroup": "openshift_cluster_2"
      },
      "resourceGroup": "openshift_cluster_2",
      "subnet": {
        "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworks/TestVNet1/subnets/GatewaySubnet",
        "resourceGroup": "openshift_cluster_2"
      }
    }
  ],
  "location": "eastus",
  "name": "VNet1GW",
  "provisioningState": "Updating",
  "resourceGroup": "openshift_cluster_2",
  "resourceGuid": "c75f0d52-b835-4c3d-b682-23dfb9559797",
  "sku": {
    "capacity": 2,
    "name": "VpnGw1",
    "tier": "VpnGw1"
  },
  "tags": null,
  "type": "Microsoft.Network/virtualNetworkGateways",
  "vpnClientConfiguration": null,
  "vpnType": "RouteBased"
}
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ az network vnet-gateway show -n VNet1GW -g openshift_cluster_2
{
  "activeActive": false,
  "bgpSettings": null,
  "enableBgp": false,
  "etag": "W/\"ccb66e8a-5046-4e94-abd7-ce5d1359df76\"",
  "gatewayDefaultSite": null,
  "gatewayType": "Vpn",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW",
  "ipConfigurations": [
    {
      "etag": "W/\"ccb66e8a-5046-4e94-abd7-ce5d1359df76\"",
      "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW/ipConfigurations/vnetGatewayConfig0",
      "name": "vnetGatewayConfig0",
      "privateIpAllocationMethod": "Dynamic",
      "provisioningState": "Updating",
      "publicIpAddress": {
        "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/publicIPAddresses/VNet1GWIP",
        "resourceGroup": "openshift_cluster_2"
      },
      "resourceGroup": "openshift_cluster_2",
      "subnet": {
        "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworks/TestVNet1/subnets/GatewaySubnet",
        "resourceGroup": "openshift_cluster_2"
      }
    }
  ],
  "location": "eastus",
  "name": "VNet1GW",
  "provisioningState": "Updating",
  "resourceGroup": "openshift_cluster_2",
  "resourceGuid": "c75f0d52-b835-4c3d-b682-23dfb9559797",
  "sku": {
    "capacity": 2,
    "name": "VpnGw1",
    "tier": "VpnGw1"
  },
  "tags": null,
  "type": "Microsoft.Network/virtualNetworkGateways",
  "vpnClientConfiguration": null,
  "vpnType": "RouteBased"
}

[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ az network vnet-gateway show -n VNet4GW -g openshift_cluster
{
  "activeActive": false,
  "bgpSettings": null,
  "enableBgp": false,
  "etag": "W/\"1ff1bd47-c3af-4744-ad22-3c178b81e375\"",
  "gatewayDefaultSite": null,
  "gatewayType": "Vpn",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW",
  "ipConfigurations": [
    {
      "etag": "W/\"1ff1bd47-c3af-4744-ad22-3c178b81e375\"",
      "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW/ipConfigurations/vnetGatewayConfig0",
      "name": "vnetGatewayConfig0",
      "privateIpAllocationMethod": "Dynamic",
      "provisioningState": "Updating",
      "publicIpAddress": {
        "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/publicIPAddresses/VNet4GWIP",
        "resourceGroup": "openshift_cluster"
      },
      "resourceGroup": "openshift_cluster",
      "subnet": {
        "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworks/TestVNet4/subnets/GatewaySubnet",
        "resourceGroup": "openshift_cluster"
      }
    }
  ],
  "location": "westus",
  "name": "VNet4GW",
  "provisioningState": "Updating",
  "resourceGroup": "openshift_cluster",
  "resourceGuid": "c49fdeb1-c78c-4657-8c11-f7df08238f30",
  "sku": {
    "capacity": 2,
    "name": "VpnGw1",
    "tier": "VpnGw1"
  },
  "tags": null,
  "type": "Microsoft.Network/virtualNetworkGateways",
  "vpnClientConfiguration": null,
  "vpnType": "RouteBased"
}
[admin_azure@ovs-1 ~]$ /subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW
-bash: /subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW: No such file or directory
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ az network vpn-connection create -n VNet1ToVNet4 -g TestRG1 --vnet-gateway1 /subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW -l eastus --shared-key "aabbcc" --vnet-gateway2 /subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW
Resource group 'TestRG1' could not be found.
[admin_azure@ovs-1 ~]$ az network vpn-connection create -n VNet1ToVNet4 -g openshift_cluster_2 --vnet-gateway1 /subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW -l eastus --shared-key "aabbcc" --vnet-gateway2 /subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW
 - Running ..
 - Running ..
 - Running ..


{
  "resource": {
    "connectionStatus": "Unknown",
    "connectionType": "Vnet2Vnet",
    "egressBytesTransferred": 0,
    "enableBgp": false,
    "ingressBytesTransferred": 0,
    "provisioningState": "Succeeded",
    "resourceGuid": "abbd9b60-38d2-4351-9e12-685dd1ed1142",
    "routingWeight": 10,
    "sharedKey": "aabbcc",
    "virtualNetworkGateway1": {
      "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW",
      "resourceGroup": "openshift_cluster_2"
    },
    "virtualNetworkGateway2": {
      "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW",
      "resourceGroup": "openshift_cluster"
    }
  }
}
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ az network vpn-connection create -n VNet4ToVNet1 -g openshift_cluster --vnet-gateway1 /subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW --shared-key "aabbcc" --vnet-gateway2 /subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW
{
  "resource": {
    "connectionStatus": "Unknown",
    "connectionType": "Vnet2Vnet",
    "egressBytesTransferred": 0,
    "enableBgp": false,
    "ingressBytesTransferred": 0,
    "provisioningState": "Succeeded",
    "resourceGuid": "89be7ef2-21b2-4559-bab5-d47d9e86b37d",
    "routingWeight": 10,
    "sharedKey": "aabbcc",
    "virtualNetworkGateway1": {
      "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Network/virtualNetworkGateways/VNet4GW",
      "resourceGroup": "openshift_cluster"
    },
    "virtualNetworkGateway2": {
      "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Network/virtualNetworkGateways/VNet1GW",
      "resourceGroup": "openshift_cluster_2"
    }
  }
}
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ az vm create --resource-group openshift_cluster --name master-ose-1  --image RedHat:RHEL:7-RAW:7.4.2018010506 --size Standard_D3_v2 --generate-ssh-keys
{
  "fqdns": "",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Compute/virtualMachines/master-ose-1",
  "location": "westus",
  "macAddress": "00-0D-3A-32-8F-9B",
  "powerState": "VM running",
  "privateIpAddress": "10.41.0.4",
  "publicIpAddress": "40.78.107.224",
  "resourceGroup": "openshift_cluster",
  "zones": ""
}
[admin_azure@ovs-1 ~]$ az vm create --resource-group openshift_cluster --name master-ose-2  --image RedHat:RHEL:7-RAW:7.4.2018010506 --size Standard_D3_v2 --generate-ssh-keys{
  "fqdns": "",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster/providers/Microsoft.Compute/virtualMachines/master-ose-2",
  "location": "westus",
  "macAddress": "00-0D-3A-36-3B-16",
  "powerState": "VM running",
  "privateIpAddress": "10.41.0.5",
  "publicIpAddress": "138.91.196.49",
  "resourceGroup": "openshift_cluster",
  "zones": ""
}
[admin_azure@ovs-1 ~]$ az vm create --resource-group openshift_cluster_2 --name master-ose-3  --image RedHat:RHEL:7-RAW:7.4.2018010506 --size Standard_D3_v2 --generate-ssh-keys
{
  "fqdns": "",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Compute/virtualMachines/master-ose-3",
  "location": "eastus",
  "macAddress": "00-0D-3A-10-77-DA",
  "powerState": "VM running",
  "privateIpAddress": "10.11.0.4",
  "publicIpAddress": "52.226.134.255",
  "resourceGroup": "openshift_cluster_2",
  "zones": ""
}
[admin_azure@ovs-1 ~]$ az vm create --resource-group openshift_cluster_2 --name node-1  --image RedHat:RHEL:7-RAW:7.4.2018010506 --size Standard_B2ms --generate-ssh-keysDeployment failed. Correlation ID: c2934ecf-f3c0-46cc-991b-ec52dc7f6801. {
  "error": {
    "code": "SkuNotAvailable",
    "message": "The requested size for resource '/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Compute/virtualMachines/node-1' is currently not available in location 'eastus' zones '' for subscription 'ef312dee-930a-4ce4-9176-b950809299b8'. Please try another size or deploy to a different location or zones. See https://aka.ms/azureskunotavailable for details."
  }
}
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ 
[admin_azure@ovs-1 ~]$ az vm create --resource-group openshift_cluster_2 --name node-1  --image RedHat:RHEL:7-RAW:7.4.2018010506 --size Standard_A2 --generate-ssh-keys
{
  "fqdns": "",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Compute/virtualMachines/node-1",
  "location": "eastus",
  "macAddress": "00-0D-3A-13-7C-AA",
  "powerState": "VM running",
  "privateIpAddress": "10.11.0.5",
  "publicIpAddress": "52.170.252.55",
  "resourceGroup": "openshift_cluster_2",
  "zones": ""
}
[admin_azure@ovs-1 ~]$ az vm create --resource-group openshift_cluster_2 --name node-2  --image RedHat:RHEL:7-RAW:7.4.2018010506 --size Standard_A2 --generate-ssh-keys
{
  "fqdns": "",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Compute/virtualMachines/node-2",
  "location": "eastus",
  "macAddress": "00-0D-3A-15-02-7D",
  "powerState": "VM running",
  "privateIpAddress": "10.11.0.6",
  "publicIpAddress": "52.191.115.34",
  "resourceGroup": "openshift_cluster_2",
  "zones": ""
}
[admin_azure@ovs-1 ~]$ az vm create --resource-group openshift_cluster_2 --name node-3  --image RedHat:RHEL:7-RAW:7.4.2018010506 --size Standard_A2 --generate-ssh-keys
{
  "fqdns": "",
  "id": "/subscriptions/ef312dee-930a-4ce4-9176-b950809299b8/resourceGroups/openshift_cluster_2/providers/Microsoft.Compute/virtualMachines/node-3",
  "location": "eastus",
  "macAddress": "00-0D-3A-15-0E-8C",
  "powerState": "VM running",
  "privateIpAddress": "10.11.0.7",
  "publicIpAddress": "52.226.133.221",
  "resourceGroup": "openshift_cluster_2",
  "zones": ""
}
[admin_azure@ovs-1 ~]$ ssh 52.226.133.221
Warning: Permanently added '52.226.133.221' (ECDSA) to the list of known hosts.
[admin_azure@node-3 ~]$ ping 10.41.0.5
PING 10.41.0.5 (10.41.0.5) 56(84) bytes of data.
64 bytes from 10.41.0.5: icmp_seq=1 ttl=62 time=73.3 ms
64 bytes from 10.41.0.5: icmp_seq=2 ttl=62 time=72.3 ms
^C
--- 10.41.0.5 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms

```

https://docs.microsoft.com/en-us/azure/virtual-machines/windows/portal-create-fqdn

Allocate a FQDN for the Haproxy VM as that will be the openshift_master_cluster_hostname and openshift_master_cluster_public_hostname

Edit the docker config OPTIONS on all the VMs as follows:

```

[root@node-2 admin_azure]#  cat /etc/sysconfig/docker
# /etc/sysconfig/docker

# Modify these options if you want to change the way the docker daemon runs
OPTIONS=' --selinux-enabled     --log-driver=journald  --signature-verification=False'
if [ -z "${DOCKER_CERT_PATH}" ]; then
    DOCKER_CERT_PATH=/etc/docker
fi

# Do not add registries in this file anymore. Use /etc/containers/registries.conf
# from the atomic-registries package.
#

# On an SELinux system, if you remove the --selinux-enabled option, you
# also need to turn on the docker_transition_unconfined boolean.
# setsebool -P docker_transition_unconfined 1

# Location used for temporary files, such as those created by
# docker load and build operations. Default is /var/lib/docker/tmp
# Can be overriden by setting the following environment variable.
# DOCKER_TMPDIR=/var/tmp

# Controls the /etc/cron.daily/docker-logrotate cron job status.
# To disable, uncomment the line below.
# LOGROTATE=false

# docker-latest daemon can be used by starting the docker-latest unitfile.
# To use docker-latest client, uncomment below lines
#DOCKERBINARY=/usr/bin/docker-latest
#DOCKERDBINARY=/usr/bin/dockerd-latest
#DOCKER_CONTAINERD_BINARY=/usr/bin/docker-containerd-latest
#DOCKER_CONTAINERD_SHIM_BINARY=/usr/bin/docker-containerd-shim-latest
ADD_REGISTRY='--add-registry registry.access.redhat.com'


```

```
[root@haproxy openshift-ansible]# cat /etc/haproxy/haproxy.cfg 
#global settings
#---------------------------------------------------------------------
global
    maxconn     20000
    log         /dev/log local0 info
    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    user        haproxy
    group       haproxy
    daemon

    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats

#---------------------------------------------------------------------
# common defaults that all the 'listen' and 'backend' sections will
# use if not designated in their block
#---------------------------------------------------------------------
defaults
    mode                    http
    log                     global
    option                  httplog
    option                  dontlognull
#    option http-server-close
    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
    timeout http-request    10s
    timeout queue           1m
    timeout connect         10s
    timeout client          300s
    timeout server          300s
    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 20000

listen stats :9000
    mode http
    stats enable
    stats uri /

frontend  k8s-api-server-frontend
    bind *:8443
    default_backend k8s-api-server-backend
    mode tcp
    option tcplog

backend k8s-api-server-backend
    balance source
    mode tcp
   server master-ose-1.westus.cloudapp.azure.com 10.41.0.4:8443 check
   server master-ose-2.westus.cloudapp.azure.com 10.41.0.5:8443 check
   server master-ose-3.westus.cloudapp.azure.com 10.11.0.4:8443 check

frontend  nuage-rest-server
    bind *:80
    default_backend nuage-rest-server-backend
    mode tcp
    option tcplog

backend nuage-rest-server-backend
    balance source
    mode tcp
   server master-ose-1.westus.cloudapp.azure.com 10.41.0.4:80 check
   server master-ose-2.westus.cloudapp.azure.com 10.41.0.5:80 check
   server master-ose-3.westus.cloudapp.azure.com 10.11.0.4:80 check

```

These 2 keys are important for ansible nodes file

ansible_ssh_user=admin_azure
ansible_become=true


```

[root@haproxy openshift-ansible]# yum install pycrypto
[root@haproxy openshift-ansible]# sudo pip install ansible==2.3


[root@haproxy openshift-ansible]# cat nodes
[OSEv3:children]
masters
etcd
nodes
[OSEv3:vars]
openshift_enable_service_catalog=false
ansible_ssh_user=admin_azure
ansible_become=true
ansible_become_user=root
openshift_master_portal_net=172.30.0.0/16
osm_cluster_network_cidr=70.70.0.0/16
openshift_deployment_type=openshift-enterprise
openshift_docker_additional_registries=registry.access.redhat.com
osm_host_subnet_length=6
openshift_pkg_version=-3.7.9
openshift_use_openshift_sdn=False
openshift_use_nuage=True
openshift.common._use_nuage=True
os_sdn_network_plugin_name=cni
#is_containerized=false
vsd_api_url=https://vsd01.phd.plm.nuagedemo.net:7443
vsp_version=v5_0
nuage_monitor_image_version=5.2.1-11
nuage_vrs_image_version=5.2.1-12
nuage_cni_image_version=5.2.1-11
nuage_infra_container_image_version=5.2.1-11
enterprise=openshift_scale
domain=openshift_scale
vsd_user_cert_file=/opt/ose-admin.pem
vsd_user_key_file=/opt/ose-admin-Key.pem
vsd_user=ose-admin
#slave_base_host_type=is_atomic
#master_base_host_type=is_atomic
openshift_disable_check=disk_availability,memory_availability,package_version,docker_storage,docker_image_availability,package_availability
vsc_active_ip=147.75.102.133
vsc_standby_ip=10.100.100.102
uplink_interface=eth0
nuage_openshift_monitor_log_dir=/var/log/nuage-openshift-monitor
nuage_interface_mtu=1450
openshift_master_cluster_hostname=ha-proxy.westus.cloudapp.azure.com
openshift_master_cluster_method=native
openshift_master_cluster_public_hostname=ha-proxy.westus.cloudapp.azure.com
nuage_openshift_monitor_rest_server_port=80
openshift_node_kubelet_args={'max-pods': ['110'], 'image-gc-high-threshold': ['90'], 'image-gc-low-threshold': ['80'], 'make-iptables-util-chains': ['false']}
[masters]
10.41.0.4 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure
10.41.0.5 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure
10.11.0.4 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure
[etcd]
10.41.0.4 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure
10.41.0.5 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure
10.11.0.4 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure
[nodes]
10.11.0.5 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure openshift_schedulable=True openshift_node_labels="{'region': 'infra'}"
10.11.0.4 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure openshift_node_labels="{'install-monitor': 'true'}"
10.41.0.4 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure openshift_node_labels="{'install-monitor': 'true'}"
10.41.0.5 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure openshift_node_labels="{'install-monitor': 'true'}"
10.11.0.6 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure
10.11.0.7 ansible_ssh_user=admin_azure ansible_sudo_user=admin_azure

[root@haproxy openshift-ansible]# ansible-playbook -vvvv -i nodes playbooks/byo/config.yml --private-key=/tmp/id_rsa_ovs_1
```