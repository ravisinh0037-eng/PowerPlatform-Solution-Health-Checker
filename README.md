# Power Platform Solution Health Checker

A reusable Power Automate solution that monitors Dataverse solution component activation status and generates automated health reports.

![Power Platform](https://img.shields.io/badge/Power%20Platform-Dataverse-blue)
![Power Automate](https://img.shields.io/badge/Power%20Automate-Cloud%20Flow-0066FF)
![Publisher](https://img.shields.io/badge/Publisher-Power%20Platform%20Utility-purple)
![Version](https://img.shields.io/badge/Version-1.0.0.0-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Overview

Power Platform Solution Health Checker is a reusable solution designed to monitor the activation status of selected components within Microsoft Dataverse solutions.

It automatically retrieves solution information, checks component activation status, calculates active and inactive counts, generates an HTML report, and sends automated email notifications.

The solution helps Power Platform administrators and developers monitor their Dataverse solution components without manually checking each component.

## Key Features

- **Automated Monitoring:** Runs automatically based on a configurable recurrence schedule.
- **Multiple Solution Support:** Monitor one or multiple Dataverse solutions.
- **Plugin Step Monitoring:** Identify active and inactive plugin steps.
- **Cloud Flow Monitoring:** Check cloud flow activation status.
- **Business Process Flow Monitoring:** Monitor business process flow activation status.
- **Component Status Summary:** Calculate active, inactive and total component counts.
- **HTML Reporting:** Generate formatted solution and component status reports.
- **Email Notifications:** Automatically send reports to configured recipients.
- **Environment Configuration:** Configure the solution for different Power Platform environments without changing the internal flow logic.

## Supported Components

| Component Type | Monitoring |
|---|---|
| Plugin Steps | Active / Inactive |
| Cloud Flows | Active / Inactive |
| Business Process Flows | Active / Inactive |

Additional component types can be introduced in future versions.

## Solution Architecture

The solution includes:

### Cloud Flow

**Daily Component Check**

Responsible for retrieving Dataverse solution information, processing supported components, calculating component status and sending the daily report.

### Environment Variables

| Environment Variable | Purpose |
|---|---|
| `ppu_SolutionUniqueNames` | Defines which Dataverse solutions should be monitored. |
| `ppu_NotificationRecipients` | Stores the email addresses receiving the report. |
| `ppu_PowerAppsEnvironmentURL` | Stores the Power Apps Maker Portal environment URL. |
| `ppu_PowerAppsEnvironmentName` | Stores the environment name displayed in the report. |

### Connection References

- Microsoft Dataverse
- Office 365 Outlook

## Prerequisites

Before installing the solution, ensure you have:

- A Microsoft Power Platform environment with Dataverse.
- Permission to import solutions.
- Appropriate Dataverse permissions to retrieve the required solution and component information.
- Access to Power Automate.
- An authenticated Microsoft Dataverse connection.
- An authenticated Office 365 Outlook connection.
- Permission to send email using the configured Outlook account.

## Installation Guide

### Step 1: Download the Solution

Download the latest release ZIP package from the GitHub Releases section.

### Step 2: Import the Solution

1. Open [Power Apps Maker Portal](https://make.powerapps.com).
2. Select your target environment.
3. Navigate to **Solutions**.
4. Select **Import solution**.
5. Browse and select the downloaded solution ZIP file.
6. Configure the required connection references.
7. Complete the import process.

### Step 3: Configure Connection References

Configure the following connections:

**Microsoft Dataverse**
- Select or create an authenticated Dataverse connection.
- Ensure the connection has the required permissions.

**Office 365 Outlook**
- Select or create an authenticated Outlook connection.
- Ensure the connection can send notification emails.

### Step 4: Configure Environment Variables

After importing the solution, configure all four environment variables.

| Variable | Example Configuration |
|---|---|
| `ppu_SolutionUniqueNames` | `Sales,Marketing` |
| `ppu_NotificationRecipients` | `admin@company.com;developer@company.com` |
| `ppu_PowerAppsEnvironmentURL` | `https://make.powerapps.com/environments/YOUR-ENVIRONMENT-ID` |
| `ppu_PowerAppsEnvironmentName` | `Production` |

**Important:** These are example values. Replace them with the actual values from your environment.

#### Solution Unique Names

Enter the exact unique names of the Dataverse solutions you want to monitor.

For one solution:

`Sales`

For multiple solutions:

`Sales,Marketing,CustomerService`

Use commas to separate solution names.

#### Notification Email Recipients

Enter one or multiple email addresses.

Example:

`admin@company.com;developer@company.com`

Use semicolons to separate recipients.

#### Power Apps Environment URL

Enter the Maker Portal URL containing your target environment ID.

Example:

`https://make.powerapps.com/environments/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

Do not append a solution ID or add a trailing slash.

#### Power Apps Environment Name

Enter a recognizable environment name, such as Development, Testing, UAT or Production.

### Step 5: Enable the Cloud Flow

1. Open the imported solution.
2. Open **Daily Component Check**.
3. Verify the connection references.
4. Verify all four environment variable values.
5. Turn on the cloud flow.
6. Verify the configured recurrence schedule.

### Step 6: Test the Solution

After configuration:

1. Run a test of the cloud flow where supported.
2. Review the flow run history.
3. Verify that the selected solutions are retrieved.
4. Check active and inactive component counts.
5. Verify the generated HTML report.
6. Confirm that the notification email is received.
7. Test the solution links in the email.

## Sample Report

The generated email contains solution-level and component-level information.

### Solution Summary

| Solution | Active | Inactive | Total |
|---|---:|---:|---:|
| Sales | 12 | 2 | 14 |
| Marketing | 8 | 1 | 9 |

*Illustrative example only.*

The report includes the monitored solution information and component activation status.

## Configuration and Customization

The solution is designed to be configurable through environment variables.

Users can change:

- Monitored solution names.
- Notification recipients.
- Environment URL.
- Environment name.

These configuration changes do not require modifications to the internal component-checking logic.

The recurrence trigger can also be adjusted by authorized administrators.

## Troubleshooting

| Issue | Recommended Action |
|---|---|
| Solution not appearing in report | Verify the exact solution unique name. |
| Component information missing | Check Dataverse permissions and component records. |
| Email not received | Verify recipients and Outlook connection. |
| Flow execution failed | Review flow run history and failed actions. |
| Solution links not opening | Verify the Power Apps environment URL. |
| Environment variable error | Verify that all required Current Values are configured. |
| Connection reference error | Reconnect or reconfigure the appropriate connection reference. |
| Flow not running | Check whether the flow is enabled and its recurrence settings. |

## Security Considerations

- Use authorized organizational accounts for connector authentication.
- Grant only the permissions required by the flow.
- Configure notification recipients according to organizational policies.
- Do not commit passwords, access tokens, connection credentials or other secrets to GitHub.
- Each organization must configure its own connections after importing the solution.

## Repository Structure

```text
PowerPlatform-Solution-Health-Checker/
│
├── README.md
├── LICENSE
│
├── Solution/
│   ├── Unmanaged/
│   │   └── PowerPlatformSolutionHealthChecker.zip
│   │
│   └── Managed/
│       └── PowerPlatformSolutionHealthChecker_managed.zip
│
├── Documentation/
│   ├── Implementation-Guide.md
│   ├── Installation-Guide.md
│   └── Configuration-Guide.md
│
├── Screenshots/
│   ├── Solution-Overview.png
│   ├── Environment-Variables.png
│   ├── Cloud-Flow.png
│   └── Sample-Email-Report.png
│
└── CHANGELOG.md
```

## Version Information

**Current Version:** 1.0.0.0

### Version 1.0.0.0

- Initial release of Power Platform Solution Health Checker.
- Added configurable solution monitoring.
- Added plugin step status monitoring.
- Added cloud flow status monitoring.
- Added business process flow status monitoring.
- Added active and inactive component counting.
- Added HTML-based reporting.
- Added automated email notifications.
- Added environment-specific configuration through environment variables.

## Future Enhancements

Potential future improvements include:

- Additional Dataverse component types.
- Enhanced reporting and visual summaries.
- Configurable monitoring schedules.
- Improved error reporting.
- Historical component status tracking.
- Dashboard-based monitoring.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Disclaimer

This project is provided as a reusable Power Platform utility. Organizations should validate the solution in a non-production environment before deploying it to production.

Microsoft, Power Platform, Power Automate and Dataverse are trademarks of Microsoft Corporation. This project is an independent community utility and is not an official Microsoft product.

---

**Developed with Microsoft Power Platform**

**Publisher:** Power Platform Utility  
**Publisher Prefix:** `ppu`
