# job-status-clock

A clock. Its one workflow starts a private checker about once an hour and holds none of the checker's
code, configuration or results. It is public only because scheduled runs in a public repository do not
use up Actions minutes. Its logs say nothing but an exit code.

`week.txt` changes once a week so that GitHub does not switch the idle schedule off.
