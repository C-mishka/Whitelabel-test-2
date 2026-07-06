---
title: Optimize Usage - Idle
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: FinOps
---
## Introduction

The **Manage Idle** feature allows users to scan their cloud accounts to show any resources that are in an <Glossary>Idle</Glossary> state -- meaning they're currently not in use.

To access this section of the Optimize Usage page, navigate to **Cost > Cost Optimizer  > Optimize Usage** then click on the **Manage Idle** tab.

<Image align="center" className="border" border={true} src="https://files.readme.io/6c59659-cost-optimizer-optimize-usage-manage-idle-dashboard-highlight.png" />

## Manage Idle

Cloud resources shown here can be in an <Glossary>Idle</Glossary> or <Glossary>Orphaned</Glossary> state.

1. Click **Manage Idle**. This sections shows resources that are idle and/or not being used.

On the main dashboard view, you can see a table list of your cloud accounts that contain resources that are in an idle state.

<Image title="29.png" align="center" className="border" border={true} src="https://files.readme.io/a31a586-cost-optimizer-optimize-usage-manage-idle-dashboard.png" />

Clicking the **Action** icon opens up a new view that shows you each resource, along with their state and impact level.

<Image align="center" className="border" border={true} src="https://files.readme.io/8b83253-image.png" />

Clicking again on the **Action** icon will open a similar view as shown previously, which provides an overview of an idle resource, other metrics to review, and actions to take to address it.

<Image align="center" className="border" border={true} src="https://files.readme.io/63aa35f-image.png" />

Click the **Actions** tab to view the available actions you can take based on the recommendations provided for this idle resource.

<Image align="center" className="border" border={true} src="https://files.readme.io/b1bf2a7-image.png" />

For example, If an account is not being used, then it can be deleted. In this case, the top recommendation would be to delete the resource, so you can click **Remediate Now**, complete the necessary fields, and the resource will be removed.

<Image align="center" className="border" border={true} src="https://files.readme.io/0fdbd56-image.png" />
