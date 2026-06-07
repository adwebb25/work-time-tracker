# Resume Here

## What you were doing
Setting up cron jobs to automatically open/close your apps daily.

## Status
The 3 scripts are already created and ready in ~/scripts/:
- morning_open.sh — opens time tracker + dashboard at 6am every day
- monday_open.sh  — opens shopify.html every Monday at 9am
- evening_close.sh — closes time tracker + dashboard at 9pm every day

You just need to install them into cron. That's the one step left.

## Why you quit iTerm
You needed to grant iTerm Full Disk Access in System Settings so crontab can write.

## What to do when you reopen
1. Go to System Settings → Privacy & Security → Full Disk Access
2. Confirm iTerm has the toggle ON (you were doing this when you closed)
3. Open iTerm
4. Paste this and press Enter:

printf "0 6 * * * /Users/adamwebb/scripts/morning_open.sh\n0 9 * * 1 /Users/adamwebb/scripts/monday_open.sh\n0 21 * * * /Users/adamwebb/scripts/evening_close.sh\n" | crontab -

5. Then confirm it worked:

crontab -l

You should see 3 lines printed. Done forever.
