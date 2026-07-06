---
title: Custom html block for tables
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Documentation templates
---
type **/ html** then insert:

<HTMLBlock>{`
<style>
  .content-toc {
    display: none !important;
  }
  .content-body {
    max-width: none !important;
    width: 100% !important;
}
</style>
`}</HTMLBlock>

**Example:**

<HTMLBlock>{`
<style>
  .content-toc {
    display: none !important;
  }
  .content-body {
    max-width: none !important;
    width: 100% !important;
}
</style>
`}</HTMLBlock>

**YAML**

```yaml Dimension Details
is_active: true
name: Teams
description: Teams grouped by Applications or Test Customer 1 Tenant
source: Billing
dimension_type: Custom
dimension_template_type: Custom

```
```yaml Version Configuration
start_date: 2024-11-01T11:41:28.631Z
end_date: 2025-12-31T11:41:28.631Z
enable_cost_center: true
attributes:
  - name: TeamID
    mandatory: true
    __type: AttributeDefinitionForString
    is_multiple_values_allowed: false
  - name: TeamLead
    mandatory: false
    __type: AttributeDefinitionForString
    is_multiple_values_allowed: false
grouping_rules:
  - name: DevOps
    grouping_rule_id: 6841c849575ef1f1f5b92e9e
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-01
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - Raj
    dependent_grouping_rule:
      - dimension_id: 683e16d078bcbce89c280fbc
        grouping_rule_ids:
          - 683e16d078bcbce89c280fbe
  - name: Customer Environments
    grouping_rule_id: 6841c849575ef1f1f5b92e9f
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-02
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - VN
    dependent_grouping_rule:
      - dimension_id: 683e16d078bcbce89c280fbc
        grouping_rule_ids:
          - 683e16d078bcbce89c280fbf
  - name: Quality Assurance
    grouping_rule_id: 6841c849575ef1f1f5b92ea0
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-03
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - Raj
    dependent_grouping_rule:
      - dimension_id: 683e16d078bcbce89c280fbc
        grouping_rule_ids:
          - 683e16d078bcbce89c280fc0
  - name: Shared Platform
    grouping_rule_id: 6841c849575ef1f1f5b92ea1
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-04
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - Saba
    dependent_grouping_rule:
      - dimension_id: 683e16d078bcbce89c280fbc
        grouping_rule_ids:
          - 683e16d078bcbce89c280fc1
  - name: Integrations
    grouping_rule_id: 6841c849575ef1f1f5b92ea2
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-05
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - PeruB
    dependent_grouping_rule:
      - dimension_id: 683e16d078bcbce89c280fbc
        grouping_rule_ids:
          - 683e16d078bcbce89c280fc2
  - name: Product Development
    grouping_rule_id: 6841c849575ef1f1f5b92ea3
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-06
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - Vig
    dependent_grouping_rule:
      - dimension_id: 683e16d078bcbce89c280fbc
        grouping_rule_ids:
          - 683e16d078bcbce89c280fc3
          - 683e16d078bcbce89c280fc4
          - 683e16d078bcbce89c280fc5
          - 683e16d078bcbce89c280fc6
          - 683e16d078bcbce89c280fc7
          - 683e16d078bcbce89c280fc8
  - name: Platform Development
    grouping_rule_id: 6841c849575ef1f1f5b92ea4
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-07
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - Vidya
    dependent_grouping_rule:
      - dimension_id: 683e16d078bcbce89c280fbc
        grouping_rule_ids:
          - 683e16d078bcbce89c280fc9
          - 683e16d078bcbce89c280fca
  - name: Product Managers
    grouping_rule_id: 6841c849575ef1f1f5b92ea5
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-08
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - ChrisPatt
    dependent_grouping_rule:
      - dimension_id: 683e16d078bcbce89c280fbc
        grouping_rule_ids:
          - 683e16d078bcbce89c280fcb
  - name: CSM
    grouping_rule_id: 6841c849575ef1f1f5b92ea6
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-09
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - Peter
    filters:
      __type: TenantQueryOperator
      tenant_ids:
        - 67c6bafd424280e760f8dd35
        - 67c6b9ca424280e760f863df
    dependent_grouping_rule: []
  - name: Sales Engineering
    grouping_rule_id: 6841c849575ef1f1f5b92ea7
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-10
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - SatyaN
    filters:
      __type: TenantQueryOperator
      tenant_ids:
        - 67c6bb41424280e760f8f541
    dependent_grouping_rule: []
  - name: Innovation
    grouping_rule_id: 6841c849575ef1f1f5b92ea8
    attributes:
      - name: TeamID
        __type: AttributeValueForString
        values:
          - TeamId-11
      - name: TeamLead
        __type: AttributeValueForString
        values:
          - Sam
    filters:
      __type: TenantQueryOperator
      tenant_ids:
        - 67c6baa1424280e760f8c1b6
    dependent_grouping_rule: []

```
