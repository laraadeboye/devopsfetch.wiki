DevOpsFetch uses a logging mechanism to keep track of its operations. Logs are stored in `/var/log/devopsfetch.log` and rotated daily. Each log entry includes a timestamp and a message detailing the operation performed or any issues encountered.



### Retrieving Logs
To view the logs, you can use the `cat`, `less`, or `tail` commands:
```sh
cat /var/log/devopsfetch.log
less /var/log/devopsfetch.log
tail -f /var/log/devopsfetch.log

```
### Example Log Entry
```sh
2024-07-23 14:35:12 - docker not found. Installing...
2024-07-23 14:35:45 - docker is already installed.
2024-07-23 14:36:10 - Systemd service started
2024-07-23 14:36:12 - Installation completed.
```

### The logging mechanism and how to retrieve logs.
The logging is handled by logrotate and it is configured in the following section of the devopsfetch.sh script:
```sh
cat << EOF > /etc/logrotate.d/devopsfetch
/var/log/devopsfetch.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    create 644 root root
}
EOF

```

This command creates a new logrotate configuration file for the /var/log/devopsfetch.log file. Here's a breakdown of what each line does:

1. cat << EOF > /etc/logrotate.d/devopsfetch:
    - cat is used to create a new file.
    - << EOF indicates that the input will be read until the EOF marker.
    - > /etc/logrotate.d/devopsfetch redirects the output to a new file named devopsfetch in the /etc/logrotate.d/ directory.
2. /var/log/devopsfetch.log:
    - Specifies the log file to be rotated.
3. {:
    - Begins the configuration block for the log file.
4. daily:
    - Rotates the log file daily.
5. rotate 7:
    - Keeps 7 days' worth of rotated log files.
6. compress:
    - Compresses the rotated log files using gzip.
7. missingok:
- If the log file is missing, logrotate will not throw an error.
8. notifempty:
    - Does not rotate the log file if it's empty.
9. create 644 root root:
    - Creates a new log file with:
        - Permissions: 644 (rw-r--r--)
        - Owner: root
        - Group: root
10. }:
    - Ends the configuration block.

In summary, this configuration:

- Rotates the /var/log/devopsfetch.log file daily
- Keeps 7 days' worth of rotated log files
- Compresses the rotated log files
- Creates a new log file with specific permissions and ownership if it's missing

This ensures that the log file is regularly rotated, compressed, and maintained, while also ensuring that the new log file has the correct permissions and ownership.


To view


### Conclusion
DevOpsFetch simplifies server monitoring by providing easy access to essential system information. With comprehensive logging and a modular approach, it ensures that all relevant data is collected and presented efficiently. For more detailed usage instructions, refer to the help command or this documentation.

