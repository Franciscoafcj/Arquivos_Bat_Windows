@echo off
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Feeds" /v "EnableFeeds" /d 0 /t REG_DWORD /f
shutdown -r -t 10
echo As Notícias e Interesses foram desativadas. Reiniciando o computador.
pause
