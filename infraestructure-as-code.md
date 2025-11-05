# Infraestructure as code

## Actors

### Files of OS Slackware 15

### Files of OS Slackware 15 (specific compiled)

### Specific machine configuration (e.g. Network)

### Specific software or Processes (Eldis software)

### Configuration files for Eldis software

### Scripts to perform different task
#### Distribute and compile
#### make iso
#### make usb


## Problem

Changes on configuration are necessary for specific cases, specific products or specific client.

many technians are updating the system (sometimes in paralel). these updates could be in a single host or in many hosts at same time with commands/scripts distribute.sh style. 
updates implies to update some software-process
update some configuration files
update a bash script

## Solution

The solution is to store the actual state of the whole system, in some way be able to see all subsequent changes over the whole infrastructure system.


## Options

### Ansible

### Terraform

### puppet

### CHEF

### AWS CloudFormation


