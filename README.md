# terraform-s3-backend-lab


## Questions

**When is the state file created?**  
Terraform creates a state file to record details about the resources it manages. The state file is created when you run `terraform init` or any other operation that creates or modifies resources.

**When is the lock file present?**  
The lock file is present when a command that would change infrastructure is being run. It aits until modification is complete in case two people are trying to modify infrastructure at the same time.

**Is the lock file always in the bucket after it is created?**  
No, the lock file is only present while an operation that modifies infrastructure is in progress. It is not always stored in the bucket after the operation completes.

## Screenshots

**State file:**  
![State file](state-file.jpg)

**State file with lock file:**  
![Lock file](lock-file.jpg)

