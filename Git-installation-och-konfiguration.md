
## Choco installation till windows
1. öppna powershell med admin
2. Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))


## Git installation via powershell med admin
1. Choco install git.portable
2. Om "Git" kommandot fungerar har git installerats.
3. skapa mapparna C:\code\pyintro

## Git konfiguration
1. Git init
2. Echo "# pythonintro" >> README.md
3. Dubbelkolla att filen "README.md" finns i mappen med "Dir" kommandot
4. git add . eller git add (filnamn)
5. "git status" Det ska dyka upp alla filer som behöver synkas till molnet
6. git commit -m "egen kommentar"
7. git remote add origin https://github.com/JonkeDAB/Python.git (länken till github)
8. Git push -u origin master
9. Om allt funkar ska du kunna skriva "git status" och powershell ska då säga att det inte finns något som väntar att committas.