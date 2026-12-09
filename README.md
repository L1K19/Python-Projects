"""
Amazon India Price Tracker
--------------------------
Checks a product's price, logs it to a CSV file, and emails you when the
price drops below your target.

Setup (once):
    pip install requests beautifulsoup4 pandas
    Set these environment variables (use a Gmail *App Password*):
        GMAIL_ADDRESS, GMAIL_APP_PASSWORD

Run:
    python amazon_price_tracker.py            # checks once a day, forever
    python amazon_price_tracker.py --once     # checks one time and exits
                                              # (use this with Task Scheduler / cron)
"""
