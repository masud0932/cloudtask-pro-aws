# CloudTask Pro Troubleshooting

[Back to the project overview](../README.md) · [Deployment guide](deployment.md)

| Symptom | Cause and resolution |
| --- | --- |
| The Jenkins frontend build reported that `node` or `npm` was missing. | The base Jenkins image lacked Node.js. The project used a custom Jenkins image with Node.js and npm installed. |
| The S3 upload step could not find `dist/`. | The frontend artifacts had not been generated. The Jenkins stage was updated to run `npm ci` and `npm run build` before uploading the build. |
| Jenkins could not start or check an SSM deployment. | The Jenkins role lacked required permissions. The role was updated to allow `ssm:SendCommand`, `ssm:ListCommandInvocations`, and `ssm:DescribeInstanceInformation` for the deployment workflow. |
| The backend deployment timed out. | The pipeline was updated to poll SSM command status, allow more time for completion, and print invocation output when deployment failed. |
| CloudFront returned `403 AccessDenied`. | The distribution needed `index.html` as its default root object. The S3 origin configuration and access permissions also needed correction. |
| The frontend could not determine the API endpoint. | Vite needed `VITE_API_BASE_URL` at build time. The frontend reads the value through `import.meta.env.VITE_API_BASE_URL`. |
| The API returned HTTP 500 and the logs showed that database initialization was skipped. | The deployment script was updated to pass `RUN_DB_INIT=true` to the backend container so the application could initialize its database schema. |
| The backend deployment received the wrong ARN. | Jenkins passed an EC2 instance ARN where the deployment script expected the Secrets Manager ARN. The pipeline was updated to pass the application secret ARN. |

