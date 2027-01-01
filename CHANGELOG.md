## [unreleased]

### 🚀 Features

- Implement parameterized IAM role with inline policies and update CI workflow
- Add CiSuffix parameter for IAM role naming and update template structure
- Add IAM role inline policies for AI/ML services and enhance existing policies
- Add Bedrock knowledge base policies and parameters to IAM role template
- Rename Bedrock knowledge base policy to RAG access and update descriptions
- Update CI workflow description and modify IAM role parameters
- Add kinesis:DescribeStreamSummary action to IAM role policy
- Restore push and pull_request triggers in CI workflow
- Add CloudFormation templates for parameterized IAM roles and policies
- Update path to stack configuration file in CI workflow
- Update README title and add EnableS3ReadOnlyPolicy to parameters
- Update ManagedPolicyName from LambdaBasicExecution to CloudWatch in IAM role policy
- Add EnableBedrockPolicy to attach AmazonBedrockFullAccess managed policy in IAM role
- Update managed policy naming convention to include role and project context
- Update managed policy naming convention to use StackIdSegment for uniqueness
- Add textract:AnalyzeExpense permission to IAM role policy
- Add RoleDescription parameter to IAM role for optional description

### 🐛 Bug Fixes

- Update path to stack-config.json for IAM role inline policies
- Uncomment path to ci.yaml in CI workflow triggers
- Update CI workflow paths to target IAM role inline policies
- Comment out logs:CreateLogGroup action in IAM role policy

### ⚙️ Miscellaneous Tasks

- Remove package.json file and its associated configurations- #2
- Remove unused configuration files and scripts
