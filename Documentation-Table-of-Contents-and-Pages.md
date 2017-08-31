All,

As part of the rewrite of the Cacti documentation, I have pulled together the Table of Contents from the 0.8.x manual.  This document will be reworked until such time as the top level material is agreed to.  After which, we will document each section into separate markdown files tied together back to the main index.md file in the documentation repository.

# Table of Contents

## Installation

### Requirements

### Installing Under UNIX/Linux
1. Required Packages for RPM-based Operating Systems
2. Ports for FreeBSD
3. Configure PHP
4. Configure the Webserver (Apache)
5. Configure MySQL
6. Install and Configure Cacti
7. (Optional) Install and Configure Spine

### Installing Under Windows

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

## Authentication Methods
1. Basic Authentication
2. Web Basic Authentication
3. LDAP/AD Authentication
4. Multiple LDAP/AD Authentication

## User Templates
1. Template Accounts
2. Guest Accounts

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
5. Deleting User groups

## Cacti Settings

## Plugins

## Advanced Topics

### Graph a Single SNMP OID

### Data Input Methods
    * Creating a Data Input Method
    * Making Your Scripts Work With Cacti

### Data Queries
    * Creating a Data Query
    * SNMP Query XML Syntax
    * Script Query XML Syntax

### Templates
    * Data Templates
    * Graph Templates
    * Device Templates
    * Aggregate Templates
    * Color Templates

### Import/Export
    * Import Templates
    * Export Templates

### PHP Script Server
    * Using the Script Server
    * Upgrade Steps for the Example HostMib Data Queries
    * Migration of Existing PHP Scripts to Script Server
    * Testing Your Script in the Script Server

### Spine
    * Running spine in Read Only
    * Capturing Spine Output
    * Debugging Spine
    * Optimizing Spine Threading
    * Proper Database Configuration

## Help

### How To
    * Simplest Method of Going from Script to Graph (Walkthrough)

### Frequently Asked Questions

## Reference

### Variables
    * Graph Variables
    * Device Variables

### RRDTool Specific Features
    * Graph Items
    * GPRINT Presets
    * RPN Math
    * CDEFs
    * VDEFS

### Command Line Scripts
    * Rebuild Poller Cache
    * Re-Index Hosts
    * Empty Poller Output Table
    * Reapply Suggested Names to Graphs
    * Copy Local Cacti Users
    * Add a New Device
    * Associate a Data Query to an existing Host
    * Associate a Graph Template to an existing Host
    * Add a New Graph
    * Add Items to a Tree
    * Add Graph Permissions
    * Repair Database
    * Recalculating Database Cardinality

### Debugging
    * Check Cacti Log File
    * Check Basic Data Gathering
    * Check Cacti's poller
    * Check MySQL updating
    * Check rrd file updating
    * Check rrd file ownership
    * Check rrd file numbers
    * Check rrdtool graph statement
    * Miscellaneous
    * RPM Installation?
    * Not NaN, but 0 (zero) values?
