
### All dependent packages
validators  
numpy  
requests  
python-mpd2  
beeprint  

python-pycurl  
python-alsaaudio  
python-pygame  
python-gobject  
python-xlib  
python-wicd   


Wifi based on **wicd**  

Music based on **mpd**  

#### GameShell Launcher Development environment setup:  

Host os: debian9.4 netinst   
WM: TWM  

#### Install dependencies

```
sudo apt-get -y install python-pip   
sudo apt-get -y install mpd ncmpcpp   
sudo killall mpd  

sudo apt-get -y install python-wicd  wicd  wicd-curses python-pycurl python-alsaaudio python-pygame python-gobject python-xlib   

sudo pip install validators numpy requests python-mpd2  

sudo apt-get -y install git libuser
```

#### Synchronize user settings

> username: cpi,password:cpi  
> group id is: 31415  
> group name is :cpifav  


```
$ sudo su  
# adduser cpi  
# groupadd cpifav -g 31415  
# adduser cpi cpifav  
# reboot  
```

#### Synchronize Home directory folder structure

```
mkdir -p /home/cpi/apps/emulators  

mkdir -p /home/cpi/games  

mkdir -p /home/cpi/music  
```

#### mpd config

```
music_directory   "/home/cpi/music"
playlist_directory    "/home/cpi/music/playlists"
db_file     "/home/cpi/music/tag_cache"
log_file      "/tmp/mpd.log"
pid_file      "/tmp/mpd.pid"
state_file      "/home/cpi/music/mpd_state"
sticker_file     "/home/cpi/music/sticker.sql"
user        "cpi"
bind_to_address   "/tmp/mpd.socket"
auto_update    "yes"
auto_update_depth "3" 
input {
        plugin "curl"
}

audio_output {
  type    "alsa"
  name    "My ALSA Device"
}

audio_output {
    type                    "fifo"
    name                    "my_fifo"
    path                    "/tmp/mpd.fifo"
    format                  "44100:16:2"
}

filesystem_charset    "UTF-8"
```
Put the config file anywhere user **cpi** can access it   
then   
>mpd mpd_cpi.conf   

to start mpd 


#### Download and run 

```
cd /home/cpi/apps
git clone https://github.com/clockworkpi/launcher.git

./launcher/load.sh  

```
