# terraform-s3-backend-lab

## Instructions
### Setup
1. Create S3 bucket
```
./create-bucket <bucketName>
```

2. Intialize directory to install plugins and be able to run Terraform commands
```
terraform init
```

3. See what infrastructure Terraform will create
```
terraform plan
```

4. Create infrastructure
```
terraform apply
```

### Cleanup
1. Delete created infrastructure
```
terraform destroy
```

2. Delete S3 bucket
```
./delete-bucket <bucketName>
```

## Questions
1. When is the state file created?
- This file is created after using the command `terraform init`

2. When is the lock file present?
- This file is created after using the command `terraform apply` (but before saying "yes" to actually creating the infrastructure)

3. Is the lock file always in the bucket after it is created
- No, it is deleted after the infrastructure is created by terraform

## Screenshots
![During terraform apply](images/during_terraform_apply.png)

![After terraform apply](images/after_terraform_apply.png)

![During terraform destroy](images/during_terraform_destroy.png)
