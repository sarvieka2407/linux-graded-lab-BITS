# Secure Project Workspace Setup

## Objective

To create a secure project workspace, configure permissions, verify ownership, and understand Linux file protection.

## Commands Used

```bash
mkdir ProjectWorkspace
cd ProjectWorkspace
mkdir Docs Source Backup
touch Docs/plan.txt
touch Source/code.txt
ls -l
chmod 750 Docs
ls -ld Docs
umask
```

## Files Included

- Project_Workspace_Report.txt
- screenshots/

## Summary

A secure project workspace was created with separate folders for documentation, source code, and backups. File permissions, ownership, and the default umask were examined to understand how Linux protects project data.