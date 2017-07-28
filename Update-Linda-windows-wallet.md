How to update a your wallet.

If you have Linda in your current wallet
Securely copy Backup your wallet.dat file, use File->backup wallet in the menu

Edit the Linda.conf file:
Windows
C:\Users\{user}\AppData\Roaming\Linda\Linda.conf

Linux:
~/.Linda/Linda.conf

At the bottom you will see
Delete:
“addnode=185.82.200.183
addnode=185.183.98.13”

Type in:
“
addnode=45.32.77.164
addnode=104.238.159.161
“

Download the new Linda-qt.exe
Delete your old Linda-qt.exe

Load the new Linda-qt.exe
When its open open help-> about linda, check on the right, the updated wallet will show
Linda version 1.0.1.1-g
