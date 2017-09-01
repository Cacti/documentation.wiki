All,

As part of the rewrite of the Cacti documentation, I have pulled together the Table of Contents from the 0.8.x manual.  This document will be reworked until such time as the top level material is agreed to.  After which, we will document each section into separate markdown files tied together back to the main index.md file in the documentation repository.

# Table of Contents

## Preface 

### What is Cacti?
### Cacti's History
### Cacti's Future

## Installation

### Primary Cacti Requirements

### Installation
1. Required Packages for RPM-based Operating Systems
2. Ports for FreeBSD
3. Configure PHP
4. Configure the Webserver (Apache)
5. Configure MySQL
6. Install and Configure Cacti
7. (Optional) Install and Configure Spine

### Specific Windows Challenges

### Upgrading Cacti

## Basics

### Principles of Operation

#### Architecture
1. Main Cacti Web Server and Poller
2. Remote Data Collectors
3. Devices
4. Plugins

#### Data Collection Process
1. Data Collectors/Pollers
2. Poller Items
3. Poller Output
4. RRDfile Storage
5. Plugin Interaction

#### Data Source Construction and Organization
1. RRDfile Layout and Design
   - Data Sources
   - Round Robin Archives
   - GUAGE, COUNTER, DERIVE
   - Consolidation Functions
   - Steps, Rows, XFiles Factor, Heartbeat
2. Data Source Profiles
   - Poller Interval
   - Round Robin Archives
   - Consolidation Functions
   - Steps, Rows, and Heartbeat
2. Data Retrieval Methods
   - SNMP Get 
   - SNMP Walk
   - Script Based
   - Script Server Based
3. Data Queries
   - Theory of Operation
   - Input, Output and Input/Output Variables
   - XML Files and Design
   - Re-Indexing and Methods
   - Script Design and Structure
   - Mapping XML Columns to RRDfile Data Sources
3. Data Storage
   - RRA Directory
   - Structured Paths
   - RRD Proxy

### Graph Creation and Management Overview
1. New Graphs
2. Graph Management
3. Aggregate Graph Management
4. Graph Templates
5. Aggregate Templates
6. Graph Items
   - Gprint Presets
   - CDEFS
   - VDEFS
   - Colors
   - Color Templates

### How to Graph Your Network
1. Device, Graph and Tree Automation
2. Creating a Device
3. Creating the Graphs

### Viewing Graphs
1. Graph Tree View
2. Graph List View
3. Graph Preview

## Authentication Settings

### Authentication Methods
1. Basic Authentication
2. Web Basic Authentication
3. LDAP/AD Authentication
4. Multiple LDAP/AD Authentication

### Special Users
1. Template Accounts
2. Guest Account

### User Management
1. Editing a User
2. Creating a User
3. Copying a User
4. Enable/Disable Users
5. Batch Copy Users
6. Deleting Users
7. Guest (Anonymous) Access

### User Group Management
1. Editing a User Group
2. Creating a User Group
3. Copying a User Group
4. Enable/Disable User Groups
5. Deleting User Groups

### User and Group Permissions
1. Cacti's Realm based Permissions System
2. Interaction between User and Group permissions
3. Graph Permissions
4. Device Permissions
5. Graph Template Permissions
6. Tree Permissions
7. Plugin Permissions

### User Domains
1. Creating a User Domain
2. Editing a User Domain
3. Setting a User Domain as Default
4. Enable/Disable User Domain
5. Deleting a User Domain

## Cacti Settings

### General Settings
1. Event Logging
2. Log Settings
3. Other Defaults
4. Other Settings
5. Automation

### Paths
1. Required Tool Paths
2. Logging
3. Alternative Poller Path
4. RRD Cleaner

### Device Defaults
1. General Defaults
2. SNMP Defaults
3. Availability/Reachability
4. Up/Down Settings

### Poller (Data Collection)
1. General Settings
2. Spine Specific Execution Parameters

### Data Storage
1. General Settings
2. RRDtool Proxy Server
3. RRDtool Proxy Server - Backup

### Visual
1. Theme Settings
2. Table Settings
3. Graph/Data Source/Data Query Settings
4. Log Management
5. RRDtool Graph Watermark
6. Log View Settings
7. Real-time Graphs
8. RRDtool Graph Font Control

### Authentication
1. General Settings
2. Special Users
3. Local Account Complexity Requirements
4. Account Locking

### Data Source Statistics
1. Data Source Statistics
2. Debugging

### Performance
1. On-demand RRD Update Settings
2. Image Caching
3. Process Interlocking

### Spikes
1. Spike Kill Settings
2. Batch Spike Kill Settings

### Mail/Reporting/DNS
1. URL Linking
2. Emailing Options
3. SMTP Options
4. Reporting Presets
5. DNS Options

## Extending the Cacti User Interface and Operations

### External Links
1. Page Placement Options
2. Adding an External Link
3. Assigning Permissions to External Links
4. Enabling/Disabling External Links
5. Removing and External Link

### Plugins
1. What is a Plugin
2. Obtaining Plugins
3. Testing Plugins
4. Installing and Enabling Plugins
5. Disabling a Plugin
6. Automatic Disabling of a Plugin
7. Uninstalling a Plugin

## Advanced Topics

### Graph a Single SNMP OID

### Data Input Methods
1. Creating a Data Input Method
2. Making Your Scripts Work With Cacti

### Data Queries
1. Creating a Data Query
2. SNMP Query XML Syntax
3. Script Query XML Syntax

### Templates
1. Data Templates
2. Graph Templates
3. Device Templates
4. Aggregate Templates
5. Color Templates

### Import/Export
1. Import Templates
2. Export Templates

### PHP Script Server
1. Using the Script Server
2. Upgrade Steps for the Example HostMib Data Queries
3. Migration of Existing PHP Scripts to Script Server
4. Testing Your Script in the Script Server

### Spine
1. Running spine in Read Only
2. Capturing Spine Output
3. Debugging Spine
4. Optimizing Spine Threading
5. Proper Database Configuration

## Help

### How To
1. Simplest Method of Going from Script to Graph (Walkthrough)

### Frequently Asked Questions

## Reference

### Variables
1. Graph Variables
2. Device Variables

### RRDTool Specific Features
1. Graph Items
2. GPRINT Presets
3. RPN Math
4. CDEFs
5. VDEFS

### Command Line Scripts
1. Rebuild Poller Cache
2. Re-Index Hosts
3. Empty Poller Output Table
4. Reapply Suggested Names to Graphs
5. Copy Local Cacti Users
6. Add a New Device
7. Associate a Data Query to an existing Host
8. Associate a Graph Template to an existing Host
9. Add a New Graph
10. Add Items to a Tree
11. Add Graph Permissions
12. Repair Database
13. Recalculating Database Cardinality

### Plugin Development
1. How Plugins Interact with a Cacti page
2. Required Plugin Components
2. How to Prevent Injection in your Plugins
3. How to Prevent XSS in your Plugins
4. How to Upgrade your Plugins
5. Plugin Hook Reference

### Debugging
1. Check Cacti Log File
2. Check Basic Data Gathering
3. Check Cacti's Data Collectors
4. Check MySQL Health
5. Check RRDfile Updating
6. Check RRDfile Structure
6. Check RRDfile Ownership and Sticky bit
7. Check RRDfile Numbers and Disk Cache
8. Check RRDtool Graph Statement
9. Miscellaneous
10. RPM Installation?
11. Not NaN, but 0 (zero) values?
