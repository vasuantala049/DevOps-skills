# AWS

| Component | Compute options | Release strategies |
|---|---|---|
| Static site | S3 + CloudFront, Amplify | atomic/versioned publish |
| Container | ECS Fargate (default), ECS on EC2 | rolling, blue-green, canary, linear |
| Container, needs Kubernetes | EKS | rolling; canary/blue-green with Argo Rollouts |
| Event-driven, short jobs | Lambda | all-at-once, canary, linear (aliases) |
| VM | EC2 + Auto Scaling | instance refresh, blue-green (CodeDeploy) |

Registry: ECR. Secrets: Secrets Manager or Parameter Store. CI auth: OIDC to an IAM role.
