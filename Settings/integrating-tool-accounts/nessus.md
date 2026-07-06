---
title: Tenable Nessus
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
  uri: Settings
---
## Introduction

Test Customer 1 integrates with the [Tenable Nessus](https://www.tenable.com/products/nessus/nessus-professional) platform to collect vulnerability, compliance, and system data.

Tenable Nessus is a remote security scanning tool which scans your network and raises an alert if it discovers any vulnerabilities that malicious hackers could use to gain access to any computer you have connected to that network. It does this by running over 1,200 checks on a given computer, testing to see if any of these attacks could be used to break into it or otherwise harm it.

This document describes how to use **Nessus Cloud Agent** for various instances from the Test Customer 1 console, including viewing vulnerability assessment findings.

### Minimum Requirements

* Make sure you ask a Tenable Nessus representative to enable your account.

## Install Tenable Nessus

Tenable Nessus comes in two parts: a server called **nessusd,** and a client. The server is the part of Tenable Nessus that runs the tests, and the client is used to tell the server what tests to run on which computers.

The server exists only for Unix/Linux platforms, but there are clients available for Unix/Linux, Windows, and Mac.  Therefore, once the server is set up and running, an administrator can run regularly scheduled Tenable Nessus tests using a client written for almost any platform.

To install a Tenable Nessus agent, visit the [Tenable website](https://docs.tenable.com/NessusAgent.htm).

## Set Up Tenable Nessus Integration in the Platform

1. Click **Settings** > **Integrated Tools**.

![](https://files.readme.io/97dc0c9-q2.png "q2.png")

The **Integrated Tools** window appears.

![](https://files.readme.io/73a56c9-q3.PNG "q3.PNG")

2. Click **Tenable\_Nessus**.

3. Click **Add Account**.

![](https://files.readme.io/86c33a1-q4.PNG "q4.PNG")

4. After onboarding, select the **Service Account Type**. If you have any instance in the selected cloud account, you can install a policy agent into the resources. 

5. Click **Next**. Any vulnerabilities data is captured using Tenable Nessus.

![](https://files.readme.io/ce4539a-n1.PNG "n1.PNG")

6. Click the **eye icon** to see vulnerability details.

You can see vulnerabilities by:

* Accounts
* Resource Type
* Type (Code Execution, SQL Injection, etc.)

![](https://files.readme.io/744eb28-n2.PNG "n2.PNG")
