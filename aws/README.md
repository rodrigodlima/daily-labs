# AWS notes

Short, practical notes collected while studying and testing.

## Who am I

```bash
aws sts get-caller-identity
```

## List S3 buckets with sizes

```bash
aws s3 ls s3://<bucket> --recursive --summarize --human-readable | tail -2
```

## Get latest Amazon Linux AMI via SSM

```bash
aws ssm get-parameters --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query 'Parameters[0].Value' --output text
```

## Tail CloudWatch logs

```bash
aws logs tail /aws/lambda/<fn> --follow
```

## Start SSM session instead of SSH

```bash
aws ssm start-session --target i-0123456789abcdef0
```

## Query with JMESPath

```bash
aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output table
```

## Presigned S3 URL

```bash
aws s3 presign s3://<bucket>/file.zip --expires-in 3600
```

## Assume role

```bash
aws sts assume-role --role-arn arn:aws:iam::<acct>:role/<role> --role-session-name me
```

## Find untagged EC2 instances

```bash
aws ec2 describe-instances --query 'Reservations[].Instances[?!not_null(Tags[?Key==`Owner`])].InstanceId' --output text
```

## List regions

```bash
aws ec2 describe-regions --query 'Regions[].RegionName' --output text
```

## Copy with sync and delete

```bash
aws s3 sync ./dist s3://<bucket> --delete
```

## Decode authorization error

```bash
aws sts decode-authorization-message --encoded-message <msg> --query DecodedMessage --output text | jq .
```

## Invoke a Lambda

```bash
aws lambda invoke --function-name <fn> --payload '{}' --cli-binary-format raw-in-base64-out out.json
```

## List IAM roles

```bash
aws iam list-roles --query 'Roles[].RoleName' --output text
```

## ECR login

```bash
aws ecr get-login-password | docker login --username AWS --password-stdin <acct>.dkr.ecr.<region>.amazonaws.com
```

## Update kubeconfig for EKS

```bash
aws eks update-kubeconfig --name <cluster> --region <region>
```

## Get a secret value

```bash
aws secretsmanager get-secret-value --secret-id <id> --query SecretString --output text
```

## Cost by service last month

```bash
aws ce get-cost-and-usage --time-period Start=2026-06-01,End=2026-07-01 --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
```

## Wait for an instance

```bash
aws ec2 wait instance-running --instance-ids i-0123456789abcdef0
```

## Empty and remove a bucket

```bash
aws s3 rb s3://<bucket> --force
```

## Describe security group rules

```bash
aws ec2 describe-security-group-rules --filters Name=group-id,Values=sg-0123
```

## Use a named profile

```bash
export AWS_PROFILE=lab && aws sts get-caller-identity
```
