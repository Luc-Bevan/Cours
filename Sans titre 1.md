sudo samba-tool domain set passwordsettings show
sudo samba-tool domain set passwordsettings set --complexity=off
sudo samba-tool domain set passwordsettings show
sudo samba-tool domain set passwordsettings set --min-pwd-length=2
sudo samba-tool domain set passwordsettings show
sudo samba-tool user create bob 'MotDePasse'
sudo samba-tool group add "prof"
sudo samba-tool user create Jane 'MotDePasse'
sudo samba-tool user create John 'MotDePasse'
sudo samba-tool group add "student"
sudo samba-tool group addmembers "prof" bob
sudo samba-tool group addmembers "student" Jane John
sudo samba-tool user create anonyme 'MotDePasse'
sudo mkdir -p /samba/anonymous
sudo chmod 755 /samba/anonymous
ls -ld /samba/anonymous
sudo chown anonyme:student /samba/anonymous
ls -ld /samba/anonymous
testparm 
sudo nano etc/samba/smb.conf
			#mettre ceci à la fin
			[anonymous]
				comment = Partage anonyme
				path = /samba/anonymous
				read only = no
				guest ok = yes
			Ctrl O + Ctrl X
-----------------------------------------------------------
smbclients //serveur/anonymous -U jane
smbclients //serveur/anonymous -U anonyme
mkdir a
exit
sudo systemctl restart samba-ad-dc
------------------------------ perdu --------------------------------------------
sudo nano etc/samba/smb.conf
			anonyous devient secured 
			comment de vient comment = Partage sécurisé
			read only = no
			write list = @prof Jane
			read list = John
sudo systemctl restart samba-ad-dc
sudo nano etc/samba/smb.conf
------------------------------------perdu---------------------------------------
\\server\secured
sudo mkdir /samba/secured 
ls -ld /samba/secured 
(sur client:)
smbclient //sevrveyr/secured -U bob
sur serveur
sudo chown bob:student /samba/anonymous
sudo chmod 755 /samba/anonymous
ls -ld /samba/anonymous
sur client

smbclient //serveur/secured -U jane
mkdir ne marche pas 
sudo chmod 775 /samba/secured
smbclient //serveur/secured -U jane
mkdir marche
smbclient //serveur/secured -U bob
mkdir ne marche pas 

