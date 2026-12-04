# discord-message-forwarder
Auto-forwards Discord messages from any server to your server via webhooks, preserving sender avatars, nicknames, original message links, and auto-reconnecting channels.

Complete Multi-Server forwarder.py Script
(Includes profile pictures, server nicknames, auto-reconnecting deleted channels, long message splitting over 2,000 characters, original message jump links, and error logging.)




How to Add a 3rd, 4th, or 5th Server Later

Inside the RULES = [ ... ] list near the top of forwarder.py, add a comma after the previous } block and paste another block like this:
python
    {
        "server_id": "PASTE_NEW_SERVER_ID_HERE",
        "channel_keyword": "paste-channel-word-here",
        "webhook_url": "PASTE_DESTINATION_WEBHOOK_URL_HERE"
    },
Use code with caution.
• Same destination channel: Reuse an existing webhook_url.
• New destination channel: Create a new webhook in that channel and paste its URL.
• Deleted & recreated channels: As long as the new channel name contains your channel_keyword (without the # symbol), it will reconnect automatically.


Startup Commands & Double-Click Launcher

• Run Only the Forwarder (in PowerShell / CMD):powershell
cd C:\Users\Danie\price-bot
py forwarder.py
Use code with caution.
• Run Both bot.py and forwarder.py Together (PowerShell):powershell
cd C:\Users\Danie\price-bot
Start-Process py "bot.py"; Start-Process py "forwarder.py"
Use code with caution.
• Double-Click Launcher (start_all.bat):
Save these two lines in Notepad as start_all.bat (with Save as type: All Files) inside C:\Users\Danie\price-bot:bat
start "Price Bot" cmd /k py bot.py
start "Message Forwarder" cmd /k py forwarder.py
Use code with caution.


Quick Troubleshooting Reference

• If forwarder.py stops working after a password change or token reset:
	1. Open Firefox Private Window (Ctrl + Shift + P) and log into ://discord.com with your alt account.
	2. Press F12 > click Network > type /api in the Filter box.
	3. Click any channel in Discord > click a request in the Network list > scroll down Request Headers > copy the authorization: value.
	4. Paste the new token into TOKEN = "..." in forwarder.py and save (Ctrl + S). Never click "Log Out" in that browser tab, or the token will expire immediately.
• If you get a new PC or reinstall Python:
	1. Install Python from python.org (check "Add python.exe to PATH").
	2. Run this once in Command Prompt to install the required libraries:bash
py -m pip install websocket-client requests
Use code with caution.
• Security Rules to Always Follow:
	• Never share forwarder.py or upload it to GitHub/Google Drive (it contains your alt account token and webhook URLs).
	• Always keep your alt account completely separate from your main Discord account and never give your alt account Administrator permissions on your main server.
