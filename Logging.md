Logging Strategy:

An environment variable, LOG_LEVEL, can be easily changed to adjust the granularity of logs. Logs can be viewed in Betterstack, even when running the backend locally.

DEBUG – Detailed information for diagnosing issues during development and CI testing.

INFO – High-level events such as API startup, requests processed, or significant milestones.

WARNING – Unexpected events that do not break functionality but may need attention.

ERROR – Runtime errors that require investigation.

CRITICAL – Severe failures that prevent the application from continuing.

The frameworks we use are the logging module in Python, and we send logs to Betterstack (LogtailHandler), which creates a centralized hub of our services' logs and generates dashboards using these logs. Betterstack (Logtail) also allows filtering by different types of logs, which we use to visualize the number of exceptions our service is encountering or even how many requests it is serving.

We use DEBUG-level logging in our CI (finest granularity) by setting the environment variable LOG_LEVEL to DEBUG:
[Link](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/d457db35ee180e17bbf8111db5a41f569c80a540/.github/workflows/tests.yml#L13C7-L13C23)

We use different granularity levels in our logging:

[Link](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/d457db35ee180e17bbf8111db5a41f569c80a540/backend/app/app.py#L59)
 Here we use debug logs to keep track of which endpoints are being called. They serve as checkpoints to pinpoint where something might be going wrong.

[Link](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/d457db35ee180e17bbf8111db5a41f569c80a540/backend/app/app.py#L65C9-L65C57)
 Here we use error logs to display errors in our logs. In our dashboards, we can specifically filter for these error logs and create a chart showing the number of error logs at any time.

[Link](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/d457db35ee180e17bbf8111db5a41f569c80a540/backend/app/app.py#L32)
 We use info logs to provide important updates on setup procedures in the code, etc. For example, here, the code is about to set up critical tables in our database.

[Link](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/d457db35ee180e17bbf8111db5a41f569c80a540/backend/app/routes/auth/logic.py#L41)
 In this example, we use a critical log. These are cases where a critical part of the program fails. For example, here, without loading RSA keys, none of our endpoints can be protected with authentication, which is a critical feature.

Link to Dashboard with Log Charts:
[Link](https://telemetry.betterstack.com/dashboards/LgDhty?rf=now-14d&rt=now)