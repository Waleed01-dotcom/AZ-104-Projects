# Project5: App Services + Autoscaling

<img width="1422" height="736" alt="image" src="https://github.com/user-attachments/assets/e9189b75-ba74-4e57-afb9-7c3fac22636e" />

# 1) App Service Plan:
- Create an App Service plan with a defined SKU and region


# 2) Web App & Deployment Slots:
- Deploy a web application from a GitHub repository using App Service deployment slots—specifically one production slot and one staging slot


# 3) Slot Swap:
- Perform a swap operation between the staging and production slots to demonstrate a zero-downtime deployment
- Observe which settings swap versus which stay slot-specific


# 4) Autoscaling Setting:
- Configure an Autoscaling Setting with a Condition that adds instances when CPU exceeds a threshold and removes them when it drops below another (Metric-Based)
- Another Condition using Scheduled Autoscaling, such as Scaling for weekday morning spikes (Schedule-Based)


# 5) Backup Configuration:
- Set up a backup configuration with a retention policy
