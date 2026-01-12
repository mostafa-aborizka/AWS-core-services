# IAM Users 
 - Console access (username/password)
 - Programmatic access (Access Key + Secret)
 - Note: Access keys should be rotated and never hard-coded.

# IAM Groups
 - Users with shared permissions

# IAM Roles 
 - Temporary identities
 - no permanent credentials (short lived keys)
 - Used by:
    EC2 (instance roles)
    Lambda
    EKS (IRSA)
    CI/CD pipelines (GitHub Actions, Jenkins, etc.)

# IAM policies 
 - JSON-based permission documents

# Best practices
 - Never use root account
 - Set up IAM users/groups 
 - MFA everywhere
 - Always follow the principle of least privilege: grant only the minimum permissions, data, and resources absolutely necessary to perform their specific tasks, and nothing more.
