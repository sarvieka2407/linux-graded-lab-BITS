# File System and Link Analysis

## Objective

To study Linux hard links and symbolic links by creating them and observing their behavior.

## Commands Used

```bash
echo "Linux Lab" > original.txt
ln original.txt hardlink.txt
ln -s original.txt softlink.txt
ls -li
stat original.txt
rm original.txt
ls -l
```

## Files Included

- Link_Analysis_Report.txt
- original.txt
- hardlink.txt
- softlink.txt
- screenshots/

## Summary

Hard links and symbolic links were created and compared using inode numbers and metadata. Their behavior after deleting the original file was observed and documented.