# File Access and I/O Investigation

## Objective

To investigate Linux file access, file descriptors, output redirection, error redirection, and resource limits.

## Commands Used

```bash
touch log.txt
lsof
ulimit -a
echo "Hello Linux" > output.txt
echo "Second Line" >> output.txt
ls nonexistentfile 2> error.txt
ls . nonexistentfile > alloutput.txt 2>&1
```

## Files Included

- IO_Investigation_Report.txt
- output.txt
- error.txt
- alloutput.txt
- screenshots/

## Summary

Linux file input and output operations were investigated using file descriptors, resource limits, and output/error redirection techniques.