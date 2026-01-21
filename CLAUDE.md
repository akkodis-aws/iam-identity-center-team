# Claude Code - Repository Guide

**DONT MERGE THIS**

This file provides context and guidelines for AI assistants working with the TEAM (Temporary Elevated Access Management) repository.

## Repository Overview

**TEAM** is an open-source solution that integrates with AWS IAM Identity Center to provide temporary, time-bound elevated access to multi-account AWS environments. The application allows users to request AWS account access only when needed and for specific time periods, with automatic revocation when the time expires.

## Project Purpose

TEAM addresses the security challenge of permanent elevated access by implementing just-in-time (JIT) access management:
- Users request access to specific AWS accounts via Permission Sets
- Approvers review and approve/deny requests
- Access is automatically granted for a specified duration
- Access is automatically revoked when the time period expires
- All actions are logged and auditable

## Technology Stack

### Frontend
- **React 17** - UI framework
- **AWS Amplify UI Components** - Pre-built AWS-themed components
- **AWS UI Components React** (@awsui/components-react) - CloudScape design system
- **React Router 5** - Client-side routing
- **GraphQL** - API communication layer

### Backend
- **AWS Amplify** - Application framework and deployment
- **AWS Lambda** - Serverless functions (19+ functions)
- **Python 3** - Primary backend language
- **AWS AppSync** - GraphQL API service
- **Amazon DynamoDB** - NoSQL database for state management
- **Amazon Cognito** - User authentication and authorization
- **AWS IAM Identity Center** - SSO and permission management
- **AWS Organizations** - Multi-account management
- **Amazon SNS** - Notifications
- **AWS SAM/CloudFormation** - Infrastructure as Code

## Architecture

### Key Components

1. **Frontend (React SPA)**
   - `src/components/` - UI components organized by feature
     - `Admin/` - Administrative functions (settings, approvers, eligible users)
     - `Approvals/` - Approval workflow UI
     - `Audit/` - Audit logs and session tracking
     - `Navigation/` - App navigation and layout

2. **Backend Lambda Functions** (`amplify/backend/function/`)
   - `teamRouter` - Main routing and request handling
   - `teamGetPermissionSets` - Fetch IAM Identity Center permission sets
   - `teamListGroups` - List IAM Identity Center groups
   - `teamgetAccounts` - Retrieve AWS account information
   - `teamgetOUs` - Get AWS Organizations OUs
   - `teamgetUsers` - User management
   - `teamNotifications` - SNS notification handling
   - `teamStatus` - Check access request status
   - `teamgetLogs` / `teamqueryLogs` - Audit logging
   - And more...

3. **GraphQL API** (`src/graphql/`)
   - `queries.js` - Data fetching operations
   - `mutations.js` - Data modification operations
   - `subscriptions.js` - Real-time updates

4. **Data Models** (`src/models/`)
   - Schema definitions for DynamoDB entities
   - Access requests, approvals, settings, etc.

## Development Workflow

### Prerequisites
- Node.js (compatible with React 17)
- AWS Account with appropriate permissions
- AWS Amplify CLI
- AWS IAM Identity Center configured

### Local Development
```bash
npm install          # Install dependencies
npm start            # Start development server (port 3000)
npm test             # Run tests
npm run build        # Build for production
```

### Deployment
The `deployment/` directory contains scripts and CloudFormation templates:
- `deploy.sh` - Main deployment script
- `update.sh` - Update existing deployment
- `init.sh` - Initialize deployment parameters
- `template.yml` - SAM/CloudFormation infrastructure template

## Code Guidelines

### Frontend Standards
- Use functional components with React hooks
- Follow AWS CloudScape design patterns for UI consistency
- Organize components by feature domain
- Use GraphQL queries/mutations for API calls via AWS Amplify
- Handle authentication state using Amplify Auth

### Backend Standards
- Python Lambda functions should be stateless
- Use boto3 for AWS SDK operations
- Implement proper error handling and logging
- Follow least privilege principle for IAM permissions
- Include setup.py for Python dependencies where needed

### Security Considerations
- **Never commit secrets** - Use AWS Systems Manager Parameter Store or Secrets Manager
- **Validate user permissions** - Check IAM Identity Center group membership
- **Audit all actions** - Log to DynamoDB and CloudWatch
- **Input validation** - Sanitize all user inputs
- **Time-bound access** - Enforce maximum session durations
- **Approval workflows** - Maintain separation of duties

## Key Files

- `README.md` - Main project documentation
- `CONTRIBUTING.md` - Contribution guidelines
- `package.json` - Node.js dependencies and scripts
- `parameters.js` - Configuration parameters
- `amplify/backend/backend-config.json` - Amplify backend configuration
- `deployment/template.yml` - Infrastructure as Code
- `src/App.js` - Main React application component
- `.graphqlconfig.yml` - GraphQL configuration

## Common Tasks

### Adding a New Feature
1. Check if it requires new Lambda functions or UI components
2. Update GraphQL schema if new data types are needed
3. Implement backend Lambda function in `amplify/backend/function/`
4. Create React components in `src/components/`
5. Update routing if needed
6. Add appropriate tests
7. Update documentation

### Modifying Access Policies
1. Review `teamRouter` Lambda for request handling logic
2. Check IAM permission policies in CloudFormation templates
3. Update group membership checks if needed
4. Test with multiple user roles (admin, approver, auditor, user)

### Debugging
- Frontend: Browser DevTools, React DevTools
- Backend: CloudWatch Logs for Lambda functions
- API: AppSync query console
- Database: DynamoDB console

## Testing

### User Roles
The application supports multiple roles:
- **Admin** - Configure settings, manage approvers and eligible users
- **Approver** - Review and approve/deny access requests
- **Auditor** - View audit logs and session history
- **User** - Request temporary access to AWS accounts

Test features from each role's perspective.

### Integration Points
- AWS IAM Identity Center group synchronization
- AWS Organizations account/OU discovery
- DynamoDB state management
- SNS notifications
- Lambda function invocations

## Resources

- [Documentation Site](https://aws-samples.github.io/iam-identity-center-team/)
- [AWS Blog Post](https://aws.amazon.com/blogs/security/temporary-elevated-access-management-with-iam-identity-center/)
- [ReInforce Talk](https://www.youtube.com/watch?v=a1Na2G7TTQ0)
- [Terraform Provider](https://registry.terraform.io/providers/awsteam-contrib/awsteam/latest)

## License

This project is licensed under MIT-0 License. See LICENSE file for details.

## Support

- GitHub Issues: For bug reports and feature requests
- [Feedback Form](https://www.pulse.aws/survey/PZDTVK85)
- Security Issues: Report via [AWS Vulnerability Reporting](http://aws.amazon.com/security/vulnerability-reporting/)

## Notes for AI Assistants

When working with this codebase:
- Prioritize security best practices (no hardcoded credentials, proper IAM permissions)
- Maintain consistency with AWS CloudScape design patterns in UI
- Follow the existing Lambda function structure for new backend features
- Test changes with multiple user roles to ensure proper authorization
- Document significant changes in changelog.md
- Be mindful of AWS service limits and costs in implementations
- Consider multi-account and multi-region scenarios
- Ensure backward compatibility with existing deployments where possible
