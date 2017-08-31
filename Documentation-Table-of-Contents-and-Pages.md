All,

As part of the rewrite of the Cacti documentation, I have pulled together the Table of Contents from the 0.8.x manual.  This document will be reworked until such time as the top level material is agreed to.  After which, we will document each section into separate markdown files tied together back to the main index.md file in the documentation repository.

# Table of Contents

## Installation
* Requirements
* Installing Under Unix
        Required Packages for RPM-based Operating Systems
        Ports for FreeBSD
        Configure PHP
        Configure the Webserver (Apache)
        Configure MySQL
        Install and Configure Cacti
        (Optional) Install and Configure Spine

* Installing Under Windows
* Upgrading Cacti

## Basics

* Principles of Operation
- Data Source Profiles
- Data Retrieval
- Data Storage
- Data Presentation

* Graph Creation and Management Overview
- Graphs
- Aggregate Graphs
- Graph Templates
- Aggregate Templates
- Graph Items
  - Gprint Presets
  - CDEFS
  - VDEFS
  - Colors
  - Color Templates
* How to Graph Your Network
        Creating a Device
        Creating the Graphs

* Viewing Graphs
        Graph Trees

* User Management
        Editing an existing User
        Creating a New User
        Copying a user
        Enable/Disable Users
        Batch Copy Users
        Delete Users
        Guest (Anonymous) Access

## Advanced Topics

* Graph a Single SNMP OID
* Data Input Methods
        Creating a Data Input Method
        Making Your Scripts Work With Cacti

* Data Queries
        Creating a Data Query
        SNMP Query XML Syntax
        Script Query XML Syntax

* Templates
        Data Templates
        Graph Templates
        Host Templates
        Import Templates
        Export Templates

* PHP Script Server
        Using the Script Server
        Upgrade Steps for the Example HostMib Data Queries
        Migration of Existing PHP Scripts to Script Server
        Testing Your Script in the Script Server

* Spine

## Help

* How To
        Simplest Method of Going from Script to Graph (Walkthrough)

* Frequently Asked Questions

## Reference

* Variables
        Graph Variables
        Host Variables

* RRDTool Specific Features
        GPRINT Presets
        CDEFs

* Command Line Scripts
        Rebuild Poller Cache
        Re-Index Hosts
        Empty Poller Output Table
        Reapply Suggested Names to Graphs
        Copy Local Cacti Users
        Add a New Device
        Associate a Data Query to an existing Host
        Associate a Graph Template to an existing Host
        Add a New Graph
        Add Items to a Tree
        Add Graph Permissions

* Debugging
        Check Cacti Log File
        Check Basic Data Gathering
        Check cacti's poller
        Check MySQL updating
        Check rrd file updating
        Check rrd file ownership
        Check rrd file numbers
        Check rrdtool graph statement
        Miscellaneous
        RPM Installation?
        Not NaN, but 0 (zero) values?
