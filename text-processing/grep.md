# GREP – Text Searching and Filtering

## 1. Definition
What is grep?

- grep is a Linux command-line utility used to search for patterns in files or input streams.

- It reads text line by line and displays the lines matching a specified pattern.

- It is commonly used for:

    - Searching for keywords in files.

    - Filtering application and system logs.

    - Finding specific information in configuration files.

    - Identifying errors and warnings.

    - Filtering the output of other commands using pipes.

# Grep Exercises — Answers

## Exercise 1 — Case-insensitive search
### Find every line containing `error`, regardless of capitalization.

```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -i "ERROR" application.log
2026-12-27 08:01:15 ERROR Database connection failed
2026-12-27 08:06:10 ERROR Connection timeout
2026-12-27 08:09:30 ERROR HTTP 500 Internal Server Error
2026-12-27 08:12:45 ERROR Authentication failed for user admin
2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
2026-12-27 08:19:40 ERROR Permission denied for /var/data
```

## Exercise 2 — Exclude log levels
### Display all lines except those containing `INFO` or `DEBUG`.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -v -e "INFO" -e "DEBUG" application.log
2026-12-27 08:01:15 ERROR Database connection failed
2026-12-27 08:02:30 WARNING High memory usage: 85%
2026-12-27 08:04:22 CRITICAL Database unavailable
2026-12-27 08:06:10 ERROR Connection timeout
2026-12-27 08:09:30 ERROR HTTP 500 Internal Server Error
2026-12-27 08:10:00 WARNING Disk usage reached 90%
2026-12-27 08:12:45 ERROR Authentication failed for user admin
2026-12-27 08:14:00 CRITICAL Out of memory exception
2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
2026-12-27 08:17:25 WARNING CPU usage reached 95%
2026-12-27 08:19:40 ERROR Permission denied for /var/data

```

## Exercise 3 — Exact word matching
### Find lines containing the word `Database`, but not words such as `DatabaseConnection`.
 ```
 rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -w "Database" application.log
 2026-12-27 08:01:15 ERROR Database connection failed
 2026-12-27 08:04:22 CRITICAL Database unavailable
 2026-12-27 08:08:15 INFO Database connection restored
```

## Exercise 4 — Line numbers
### Find every occurrence of `WARNING` and display its line number.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -n "WARNING" application.log
3:2026-12-27 08:02:30 WARNING High memory usage: 85%
11:2026-12-27 08:10:00 WARNING Disk usage reached 90%
18:2026-12-27 08:17:25 WARNING CPU usage reached 95%
```

## Exercise 5 — Multiple patterns
### Find lines containing either `ERROR`, `CRITICAL`, or `WARNING`.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -e "ERROR" -e "CRITICAL" -e "WARNING" application.log
2026-12-27 08:01:15 ERROR Database connection failed
2026-12-27 08:02:30 WARNING High memory usage: 85%
2026-12-27 08:04:22 CRITICAL Database unavailable
2026-12-27 08:06:10 ERROR Connection timeout
2026-12-27 08:09:30 ERROR HTTP 500 Internal Server Error
2026-12-27 08:10:00 WARNING Disk usage reached 90%
2026-12-27 08:12:45 ERROR Authentication failed for user admin
2026-12-27 08:14:00 CRITICAL Out of memory exception
2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
2026-12-27 08:17:25 WARNING CPU usage reached 95%
2026-12-27 08:19:40 ERROR Permission denied for /var/data
```

## Exercise 6 — Beginning of line
### Find all lines that start with a date in the format `YYYY-MM-DD`.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -E "^[0-9]{4}-[0-9]{2}-[0-9]{2}" application.log
2026-12-27 08:00:01 INFO Server started on port 8080
2026-12-27 08:01:15 ERROR Database connection failed
2026-12-27 08:02:30 WARNING High memory usage: 85%
2026-12-27 08:03:10 INFO User authentication successful
2026-12-27 08:04:22 CRITICAL Database unavailable
2026-12-27 08:05:45 DEBUG Retrying database connection
2026-12-27 08:06:10 ERROR Connection timeout
2026-12-27 08:07:00 INFO Recovery initiated
2026-12-27 08:08:15 INFO Database connection restored
2026-12-27 08:09:30 ERROR HTTP 500 Internal Server Error
2026-12-27 08:10:00 WARNING Disk usage reached 90%
2026-12-27 08:11:12 INFO Request processed successfully
2026-12-27 08:12:45 ERROR Authentication failed for user admin
2026-12-27 08:13:20 DEBUG Healthcheck passed
2026-12-27 08:14:00 CRITICAL Out of memory exception
2026-12-27 08:15:30 INFO Application restarted
2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
2026-12-27 08:17:25 WARNING CPU usage reached 95%
2026-12-27 08:18:00 INFO Backup completed
2026-12-27 08:19:40 ERROR Permission denied for /var/data
```

## Exercise 7 — End of line
### Find all lines ending with `failed`.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -E "failed$" application.log
2026-12-27 08:01:15 ERROR Database connection failed
```

## Exercise 8 — Count matches
### Count how many lines contain `ERROR`.
#### First way
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -E "ERROR" application.log | wc -l
6
```
#### Second way
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -c "ERROR" application.log
6
```

## Exercise 9 — Extract matching portions
### Display only the HTTP status codes appearing in the log (500 and 503).
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -oE '500|503' application.log
500
503
```

## Exercise 10 — Context
### Find every occurrence of `Database unavailable` and display the two lines before and after it.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -C 2 "Database unavailable" application.log
2026-12-27 08:02:30 WARNING High memory usage: 85%
2026-12-27 08:03:10 INFO User authentication successful
2026-12-27 08:04:22 CRITICAL Database unavailable
2026-12-27 08:05:45 DEBUG Retrying database connection
2026-12-27 08:06:10 ERROR Connection timeout
```

## Exercise 11 — Extended regular expressions
### Find lines containing either `timeout`, `unavailable`, or `failed`, case-insensitively.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -i -e "timeout" -e "unavailable" -e "FAILED" application.log
2026-12-27 08:01:15 ERROR Database connection failed
2026-12-27 08:04:22 CRITICAL Database unavailable
2026-12-27 08:06:10 ERROR Connection timeout
2026-12-27 08:12:45 ERROR Authentication failed for user admin
2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
```
## Exercise 12 — Percentage values
### Find lines containing a percentage value greater than or equal to 90.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -E "(9[0-9]|100)%" application.log
2026-12-27 08:10:00 WARNING Disk usage reached 90%
2026-12-27 08:17:25 WARNING CPU usage reached 95%
```
## Exercise 13 — Multiple conditions
### Find lines containing `ERROR` but exclude those containing `HTTP`.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep "ERROR" application.log |grep -v "HTTP"
2026-12-27 08:01:15 ERROR Database connection failed
2026-12-27 08:06:10 ERROR Connection timeout
2026-12-27 08:12:45 ERROR Authentication failed for user admin
2026-12-27 08:19:40 ERROR Permission denied for /var/data
```

## Exercise 14 — Specific timestamps
### Find all log entries between 08:10 and 08:19.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -E "08:1[0-9]:[0-9][0-9]" application.log
2026-12-27 08:10:00 WARNING Disk usage reached 90%
2026-12-27 08:11:12 INFO Request processed successfully
2026-12-27 08:12:45 ERROR Authentication failed for user admin
2026-12-27 08:13:20 DEBUG Healthcheck passed
2026-12-27 08:14:00 CRITICAL Out of memory exception
2026-12-27 08:15:30 INFO Application restarted
2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
2026-12-27 08:17:25 WARNING CPU usage reached 95%
2026-12-27 08:18:00 INFO Backup completed
2026-12-27 08:19:40 ERROR Permission denied for /var/data
```

## Exercise 15 — Authentication monitoring
### Find all lines related to authentication failures, regardless of capitalization.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -i "Authentication failed" application.log
2026-12-27 08:12:45 ERROR Authentication failed for user admin
```
## Exercise 16 — Multiple exclusions
### Find lines containing `ERROR` or `CRITICAL`, excluding lines containing `Database`.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -E "ERROR|CRITICAL" application.log | grep -iv "DATABASE"
2026-12-27 08:06:10 ERROR Connection timeout
2026-12-27 08:09:30 ERROR HTTP 500 Internal Server Error
2026-12-27 08:12:45 ERROR Authentication failed for user admin
2026-12-27 08:14:00 CRITICAL Out of memory exception
2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
2026-12-27 08:19:40 ERROR Permission denied for /var/data

```
## Exercise 17 — Empty lines
### Find empty lines in `application.log`.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -E '^$' application.log
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$
```

## Exercise 18 — Word boundaries
### Find occurrences of the word `user`, but do not match `username` or `users`.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -E "user" application.log | grep -iv "username|users"
2026-12-27 08:12:45 ERROR Authentication failed for user admin
```

## Exercise 19 — Incident investigation
### Find all lines containing `ERROR` or `CRITICAL`, ignore case, display line numbers, and display the two lines following each match.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ for l in application.log
> do
>     grep -inE "ERROR|CRITICAL" -A 2 "$l"
> done
2:2026-12-27 08:01:15 ERROR Database connection failed
3-2026-12-27 08:02:30 WARNING High memory usage: 85%
4-2026-12-27 08:03:10 INFO User authentication successful
5:2026-12-27 08:04:22 CRITICAL Database unavailable
6-2026-12-27 08:05:45 DEBUG Retrying database connection
7:2026-12-27 08:06:10 ERROR Connection timeout
8-2026-12-27 08:07:00 INFO Recovery initiated
9-2026-12-27 08:08:15 INFO Database connection restored
10:2026-12-27 08:09:30 ERROR HTTP 500 Internal Server Error
11-2026-12-27 08:10:00 WARNING Disk usage reached 90%
12-2026-12-27 08:11:12 INFO Request processed successfully
13:2026-12-27 08:12:45 ERROR Authentication failed for user admin
14-2026-12-27 08:13:20 DEBUG Healthcheck passed
15:2026-12-27 08:14:00 CRITICAL Out of memory exception
16-2026-12-27 08:15:30 INFO Application restarted
17:2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
18-2026-12-27 08:17:25 WARNING CPU usage reached 95%
19-2026-12-27 08:18:00 INFO Backup completed
20:2026-12-27 08:19:40 ERROR Permission denied for /var/data
```
## Exercise 20 — Application health analysis
### Find all lines containing `ERROR`, `CRITICAL`, or `WARNING`, exclude `DEBUG` and `INFO`, display line numbers, matching lines only, and count the total number of matching lines.
```
rimelabed@DESKTOP-UG6BFI8:~/projects/linux-bootcamp/text-processing$ grep -inE 'ERROR|CRITICAL|WARNING' application.log | grep -ivE 'DEBUG|INFO' | tee /dev/tty | wc -l
2:2026-12-27 08:01:15 ERROR Database connection failed
3:2026-12-27 08:02:30 WARNING High memory usage: 85%
5:2026-12-27 08:04:22 CRITICAL Database unavailable
7:2026-12-27 08:06:10 ERROR Connection timeout
10:2026-12-27 08:09:30 ERROR HTTP 500 Internal Server Error
11:2026-12-27 08:10:00 WARNING Disk usage reached 90%
13:2026-12-27 08:12:45 ERROR Authentication failed for user admin
15:2026-12-27 08:14:00 CRITICAL Out of memory exception
17:2026-12-27 08:16:10 ERROR HTTP 503 Service Unavailable
18:2026-12-27 08:17:25 WARNING CPU usage reached 95%
20:2026-12-27 08:19:40 ERROR Permission denied for /var/data
11
```