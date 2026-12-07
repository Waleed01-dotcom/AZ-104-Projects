# Project5: App Services + Autoscaling


# 1) App Service Plan:
- Create an App Service plan with a defined SKU and region (7:31).


# 2) Web App & Deployment Slots:
- Deploy a web application from a GitHub repository using App Service deployment slots—specifically one production slot and one staging slot (7:36).


# 3) Slot Swap:
- Perform a swap operation between the staging and production slots to demonstrate a zero-downtime deployment (and observe which settings swap versus which stay slot-specific) (7:43).


# 4) Autoscaling Rule:
Configure an autoscaling rule that adds instances when CPU exceeds a threshold and removes them when it drops below another (7:43). (Note: The speaker also suggests trying a scheduled autoscaling rule—such as scaling for weekday morning spikes—to prepare for similar exam scenarios (8:22)).


# 5) Backup Configuration:
- Set up a backup configuration with a retention policy
