
Here are the most useful PowerShell commands for everyday dev use:

---

## Navigation
```powershell
pwd              # show current directory
cd folderName    # change directory
cd ..            # go back one level
ls               # list files and folders
clear            # clear terminal
```

---

## Files & Folders
```powershell
mkdir folderName          # create folder
ni filename.txt           # create new file
copy file.txt dest\       # copy file
move file.txt dest\       # move file
del file.txt              # delete file
cat file.txt              # read file content
```

---

## System Info
```powershell
whoami                    # current user
Get-Date                  # current date/time
Get-Process               # running processes
taskkill /IM name.exe     # kill a process
```

---

## Network
```powershell
ping google.com           # ping
ipconfig                  # IP address info
curl https://example.com  # make HTTP request
```

---

## Dev Related
```powershell
node -v          # check Node version
npm -v           # check npm version
python --version # check Python version
git status       # git status
code .           # open VS Code in current folder
```

---

## Useful Tricks
```powershell
cls              # clear screen (same as clear)
history          # show command history
Tab              # auto-complete paths/commands
↑ ↓ arrows      # scroll through previous commands
```

These cover 90% of daily use! 👍