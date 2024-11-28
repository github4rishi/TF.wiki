Welcome to the TF wiki!

1. Terraform stores state of the infrastructure that is being created from the TF files.
2. This state allows terraform to map real world resources to your existing configuration.

3. Desired state and current state.

   Desired state:
   Terraform's primary function is to create, modify and destroy infrastructure resources to match the desired state described in the TF 
   configuration. Whatever code we write in the .tf files is the desired state.

   Current state:
   Current state is the actual state of a resource that is currently deployed.

4. Important pointer:
   Terraform tries to ensure that the deployed infrastructure is based on the desired state.
   If there is a difference between the two states (that is desired and current state), then terraform plan presents a description of the changes 
   necessary to achieve the desired state.

5. Explicitly setting Provider Version
   During terraform init, if version argument is not specified, the most recent provider will be downloaded during initialization.
   For production use, we should constrain the acceptable provider version via configuration, to ensure that new version with breaking changes will not 
   be automatically installed.








  




