## Installing Asterisk 
```console
apt -y upgrade
sudo apt -y install git vim curl wget libnewt-dev libssl-dev libncurses5-dev subversion libsqlite3-dev build-essential libjansson-dev libxml2-dev uuid-dev sox speex
cd /usr/local/src
wget -c http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-20-current.tar.gz
tar -xvf asterisk-20-current.tar.gz
cd asterisk-20.4.0/
./contrib/scripts/get_mp3_source.sh
./contrib/scripts/install_prereq install
cd /usr/local/src/asterisk-20.4.0/
./configure
make menuselect.makeopts
menuselect/menuselect --enable app_macro menuselect.makeopts
menuselect/menuselect --enable CORE-SOUNDS-EN-WAV menuselect.makeopts
menuselect/menuselect --enable EXTRA-SOUNDS-EN-WAV menuselect.makeopts
menuselect/menuselect --enable format_mp3 menuselect.makeopts
make
make install
make config
make samples
```
## Installing vosk-asterisk
```console
cd /usr/local/src/
git clone https://github.com/alphacep/vosk-asterisk.git
cd vosk-asterisk/
./bootstrap
./configure --with-asterisk=/usr/local/src/asterisk-20.4.0/ --prefix=/usr/src/
make
make install
```
## Copy vosk-asterisk module and config file
```console
cp /usr/local/src/vosk-asterisk/conf/res_speech_vosk.conf /etc/asterisk/
cp /usr/src/lib/asterisk/modules/res_speech_vosk.so /usr/lib/asterisk/modules/
```
## reload and verify
```console
asterisk -rx "module load res_speech_vosk.so
asterisk -rx "module show like vosk"
```
Output should be like 
```console
root@static:/usr/local/src/vosk-asterisk/res-speech-vosk# asterisk -rx "module show like vosk"
Module                         Description                              Use Count  Status      Support Level
res_speech_vosk.so             Vosk Speech Engine                       0          Running              core
1 modules loaded
```
## change vosk server
```console
vim /etc/asterisk/res_speech_vosk.conf
```
and change the url to your server. default is url = ws://localhost:2700
## Create a pjsip user for softphone
```console
vim /etc/asterisk/pjsip.conf
```
Add to the end of the file 
```
[8001]
type=endpoint
context=from-external
disallow=all
allow=ulaw
transport=transport-udp
auth=8001
aors=8001

[8001]
type=auth
auth_type=userpass
password=nUZsT&V1r58q
username=8001

[8001]
type=aor
max_contacts=1

[8002]
type=endpoint
context=from-external
disallow=all
allow=ulaw
transport=transport-udp
auth=8002
aors=8002

[8002]
type=auth
auth_type=userpass
password=nUZsT&V1r58q
username=8002

[8002]
type=aor
max_contacts=2

```
and reload asteirsk
```console
asterisk -rx "pjsip reload"
```
## Adding dialplan
```console
vim /etc/asterisk/extensions.conf
```
Add to the end of the file 
```
[from-internal]
exten => 100,1,Answer
     same => n,Wait(1)
     same => n,Playback(sounds/hello)
     same => n,SET(AI_SOUND_PATH=silence/1)
     same => n,SET(AI_NEXT_STATE=0)
     same => n(loop_and_listen),SpeechCreate
     same => n,SpeechBackground(${AI_SOUND_PATH})
     same => n,Verbose(0,Result was ${SPEECH_TEXT(0)})
     same => n,GotoIf($[ ${AI_NEXT_STATE} = 1000 ]?ai_hangup)
     same => n,GotoIf($[ ${AI_NEXT_STATE} = 2000 ]?XFER)
     same => n,AGI(client.py,${SPEECH_TEXT(0)},${AI_NEXT_STATE})
     same => n,NoOP( ------------------------------------- )
     same => n,NoOp( NEXT STATE : ${AI_NEXT_STATE} )
     same => n,NoOp( Sound PATH : ${AI_SOUND_PATH} )
     same => n,NoOp( TIMEOUT    : ${AI_TIMEOUT} )
     same => n,NoOp( Listen FLAG: ${AI_LISTEN_FLAG} )
     same => n,SET(AI_SOUND_PATH=${AI_SOUND_PATH})
     same => n,SET(AI_NEXT_STATE=${AI_NEXT_STATE})
     same => n,GotoIf($[ ${AI_LISTEN_FLAG} = False ]?loop_and_ignore:loop_and_listen)
     same => n,Goto(internal,100,loop_and_listen)
     same => n(ai_hangup),Hangup()
     same => n(XFER),Dial(PJSIP/8002)
     same => n(loop_and_ignore),SpeechCreate
     same => n,NoOp(----- We play and ignore ------- )
     same => n,Playback(${AI_SOUND_PATH})
     same => n,SpeechBackground(silence/1)
     same => n,Verbose(0,Result was ${SPEECH_TEXT(0)})
     same => n,GotoIf($[ ${AI_NEXT_STATE} = 1000 ]?ai_hangup)
     same => n,GotoIf($[ ${AI_NEXT_STATE} = 2000 ]?XFER)
     same => n,AGI(client.py,${SPEECH_TEXT(0)},${AI_NEXT_STATE})
     same => n,NoOP( ------------------------------------- )
     same => n,NoOp( NEXT STATE : ${AI_NEXT_STATE} )
     same => n,NoOp( Sound PATH : ${AI_SOUND_PATH} )
     same => n,NoOp( TIMEOUT    : ${AI_TIMEOUT} )
     same => n,NoOp( Listen FLAG: ${AI_LISTEN_FLAG} )
     same => n,SET(AI_SOUND_PATH=${AI_SOUND_PATH})
     same => n,SET(AI_NEXT_STATE=${AI_NEXT_STATE})
     same => n,GotoIf($[ ${AI_LISTEN_FLAG} = false ]?loop_and_ignore:loop_and_listen)
     same => n,Goto(internal,100,loop_and_listen)
```
reload dialplan 
```console
asterisk -rx "dialplan reload"
```
## Client.py
copy Client.py in /var/lib/asterisk/agi-bin/
and make it executable 
```console
chmod +x /var/lib/asterisk/agi-bin/Client.py
```
## Install python3 module
```console
apt install python3-websockets
apt install 
apt install python3-pip
pip3 install   pyst2 --break-system-packages
```
## test client.py
It should not give you any library errors. output should be like: 
```console
root@static:~# python3 /var/lib/asterisk/agi-bin/client.py
ARGS: ['/var/lib/asterisk/agi-bin/client.py']

ENV LINE:
class AGI: self.env = {}
Traceback (most recent call last):
  File "/var/lib/asterisk/agi-bin/client.py", line 80, in <module>
    asyncio.run(main())
  File "/usr/lib/python3.11/asyncio/runners.py", line 190, in run
    return runner.run(main)
           ^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.11/asyncio/runners.py", line 118, in run
    return self._loop.run_until_complete(task)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.11/asyncio/base_events.py", line 653, in run_until_complete
    return future.result()
           ^^^^^^^^^^^^^^^
  File "/var/lib/asterisk/agi-bin/client.py", line 44, in main
    text = sys.argv[1]
           ~~~~~~~~^^^
IndexError: list index out of range
```

## Sound file

copy sound file to /var/lib/asterisk/sound/sounds/ folder 
File format should be 16bit mono 8khz

## Firewall
Block access from all sources except your ip address ( in your network firewall) 

