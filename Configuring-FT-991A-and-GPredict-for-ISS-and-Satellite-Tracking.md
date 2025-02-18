# Configuring the FT-991A and GPredict for ISS and Satellite Tracking

When doing Satellite communications, especially when working with UHF band, the Doppler effect plays a big effect - to the extent to hinder your communication, depending of the shift.

GPredict uses satellite data and can interact with your 991A to keep your frequency at the center and sweet spot, improving your TX/RX capabilities.

To say that it is tricky is the understatement of the year, but I hope this step-by-step guide helps guide you in the journey. 

### Estimated completion time: ~ 30 minutes.

## Initial Install

1. First, ensure that you have your COM ports properly set. We will be using the **Enhanced COM Port**. Write down its number.

![1-device-manager](https://user-images.githubusercontent.com/3044503/103183118-52b44080-488f-11eb-83b3-27e96b95d5ed.png)

2. [Download **GPredict**'s latest version](https://github.com/csete/gpredict/releases) - the Windows content is the `.ZIP` file

![2-gpredict](https://user-images.githubusercontent.com/3044503/103183121-53e56d80-488f-11eb-928e-0ef03072b933.png)

3. Unzip the contents from the previous step in `C:\HAM\`

![3-install](https://user-images.githubusercontent.com/3044503/103183123-5778f480-488f-11eb-98ff-66db022bf8e7.png)

4. Go to the `C:\HAM\` folder and rename the GPredict folder to `GPREDICT`, only that.

![4-rename](https://user-images.githubusercontent.com/3044503/103183125-58118b00-488f-11eb-9d65-fadd31922396.png)

5. Now, [download **Hamlib** latest version](https://github.com/Hamlib/Hamlib/releases). Choose the EXE file that matches your operating system (probably, the 64-bit).

![5-down-hamlib](https://user-images.githubusercontent.com/3044503/103183126-58aa2180-488f-11eb-83bd-3a87ed28476a.png)

6. Install Hamlib at `c:\ham\gpredict\hamlib`

![6-install-hamlib](https://user-images.githubusercontent.com/3044503/103183132-5cd63f00-488f-11eb-9a14-6952d4b6be76.png)

## Configuring GPredict
7. Go back to `c:\ham\gpredict` and run `gpredict.exe`
8. First thing - Update the **TLE** file - this file contains updated satellite track positioning, otherwise your computer will predict the satellite position with stale data - and wrong positioning. Go to menu `Edit - Update TLE Data from Network`

![8-gpredict-run](https://user-images.githubusercontent.com/3044503/103183135-5d6ed580-488f-11eb-982c-c8294572ad32.png)

9. Follow suit and update the Satellite Transponder data - Go to menu `Edit - Update Transponder Data`

![9-update-transponder](https://user-images.githubusercontent.com/3044503/103183136-5e076c00-488f-11eb-969f-7f9046a5dc74.png)

10. Go to the `Edit` menu and select `Preferences`
11. In `Number Formats` tab, check the boxes **Show local time instead of UTC** and **Use N/S/E/W for geographical coordinates**. If you live in a country which uses imperial units, check **Use Imperial units instead of Metric** too.

![11-settings-gpredict](https://user-images.githubusercontent.com/3044503/103183137-5ea00280-488f-11eb-9e64-0cd354c076bd.png)

12. Move to the `Ground Stations` tab. Double-click at the **sample** entry
13. Give it a name. Mine I labeled it **Home**, with description **My Home**. At Location, I have written **Votorantim, Sao Paulo**. Move to the `Locator` field, and **type your grid locator** - it should populate the latitude/longitude fields. Set your estimated altitude above sea level in `Altitude`, and if you happen to know the nearby weather station, put its ICAO identifier over there. Or select one from the list. Otherwise, it is not critical (Actually, I failed to perceive the use of that field so far).

![13-set-home](https://user-images.githubusercontent.com/3044503/103183141-6495e380-488f-11eb-9600-fb4dd81a7e5a.png)

14. This is how it should look:

![14-home-set](https://user-images.githubusercontent.com/3044503/103183142-65c71080-488f-11eb-8880-33e2f0a0dba1.png)

15. Now move to the `TLE Update` tab. Check the box **Perform automatic update in the background**

![15-tle-updates](https://user-images.githubusercontent.com/3044503/103183143-65c71080-488f-11eb-8b05-e1b22ddc95b0.png)

16. Move to the `Modules` category in the left bar. In the `Layout` tab, select the **Map, table, polar and single sat (wide)** setting.

![16-modules-layout](https://user-images.githubusercontent.com/3044503/103183144-665fa700-488f-11eb-9040-add78365e949.png)

17. Go to the `Polar View` tab. Check the **Show the sky tracks automatically** tab.

![17-modules-polar](https://user-images.githubusercontent.com/3044503/103183145-66f83d80-488f-11eb-8318-c2f09f42dd60.png)

18. Move to the `Interfaces` category in the left bar. In the `Radios` tab, click in the **Add New** button.
19. Give it a `Name` - Mine is labeled **991A**. `Host` set **localhost**. Leave `Port` as is. `Radio type` use **Duplex TRX**. `PTT status` define as **Read PTT**. `VFO Up/Down` set as **B⬆️/A⬇️**. Leave the rest as is. Click **OK**.

![19-module-config-radio](https://user-images.githubusercontent.com/3044503/103183147-6790d400-488f-11eb-80fd-dc37d54c8f7b.png)

20. Click **OK** to save all settings and go back to GPredict main screen
21. At the top-right screen, above the 'target' Satellite screen, click on the **small drop-down arrow** and select **Configure**

![21-select-sat](https://user-images.githubusercontent.com/3044503/103183153-724b6900-488f-11eb-8601-c00b6d05df71.png)

22. In `Ground Station`, select `Home` that you have set in Step 13. If you want, clean-up your satellite list - I have removed everything else and just left ISS.

![22-filter-sats](https://user-images.githubusercontent.com/3044503/103183154-72e3ff80-488f-11eb-9494-72b962b72f52.png)

23. **Right-click** your favourite satellite and check **Ground Track**

![23-show-ground-tracks](https://user-images.githubusercontent.com/3044503/103183156-737c9600-488f-11eb-9527-8ec88dbe1220.png)

24. **Exit** GPredict

## Configuring Rigctl/Hamlib
25. Open the **Notepad**

![25-notepad](https://user-images.githubusercontent.com/3044503/103183158-74152c80-488f-11eb-9d37-9d9038695b3f.png)

26. Paste the following content in the Notepad:
~~~
start C:\Ham\GPredict\gpredict.exe
start C:\Ham\GPredict\hamlib\bin\rigctld.exe -v -r \\.\com4 -m 1035 -s 38400 -t 4532 -C "serial_speed=38400,stop_bits=2,rts_state=ON,dtr_state=OFF,serial_handshake=None"
~~~

27. **Change the COM port** (red arrow) to the COM port number that matches Step 1. Set the **CAT Speed** (Blue Arrows) to the number that matches your radio menu `031 - CAT RATE`.

![27-rigctl-cmd](https://user-images.githubusercontent.com/3044503/103183159-74adc300-488f-11eb-8b91-7dac957bd95b.png)

28. Save this notepad file as `c:\ham\gpredict\gpredict.cmd`

![28-save-gpredict](https://user-images.githubusercontent.com/3044503/103183176-868f6600-488f-11eb-8e99-d90bf49e929a.png)

## Action Time
29. Go to the `c:\ham\gpredict\` folder and **double-click** the `gpredict.cmd` file

![29-run-gpredict](https://user-images.githubusercontent.com/3044503/103183178-8727fc80-488f-11eb-9afb-42aa856eadb4.png)

30. If it have started successfully, you should have GPredict running and a black screen app (rigctl) running like this:

![30-rigctl-running](https://user-images.githubusercontent.com/3044503/103183180-87c09300-488f-11eb-9c38-e3dad1da8627.png)

31. Now it is the big time - at the top-right screen, above the 'target' Satellite screen, click on the **small drop-down arrow** and select **Radio Control**

![31-enter-radio-control](https://user-images.githubusercontent.com/3044503/103183182-88592980-488f-11eb-9218-17d2a7703fd6.png)

32. **FIRST** hit the **Engage** button - and then click the **Track** button - it's SHOWTIME!

![32-start-tracking](https://user-images.githubusercontent.com/3044503/103183185-88f1c000-488f-11eb-9f17-2f442885a1cb.png)

33. If everything worked fine, you will see your 991A enter the Split mode and the VFO A and VFO B frequencies changing

![33-tracking](https://user-images.githubusercontent.com/3044503/103183186-898a5680-488f-11eb-948a-2bd8c1ec6579.png)

34. Small hints - For SSTV use the **Mode V Imaging**. For the Voice Transponder/Repeater, use the **Mode V/U FM - Voice Repeater**. And finally, **Mode V/V APRS** for APRS.

![34-iss-xpndr](https://user-images.githubusercontent.com/3044503/103183187-898a5680-488f-11eb-9af5-1334687ef249.png)

## Pro-Tip
If you want to configure the radio to properly encode the required tone for the V/U ISS Repeater, use this batchfile to start gpredict:

~~~
@echo off
REM ### CONFIGURE YOUR COM PORT HERE
set COMPORT=COM4

REM ### THE BELOW BAUD RATE MUST MATCH
REM ### YOUR TRANSCEIVER BAUD RATE!
mode %COMPORT% BAUD=38400 PARITY=n DATA=8 > NUL

REM Set Freq UP; FM; Tone ENC; Tone 67; A=B; Set Freq DN; FM; Tone OFF
set CAT=FA145990000;MD0B;CT02;CN00000;AB;FA437800000;MD0B;CT00;

echo| set /p="%CAT%"> %COMPORT%

start C:\Ham\GPredict\gpredict.exe
start C:\Ham\GPredict\hamlib\bin\rigctld.exe -v -r \\.\com4 -m 1035 -s 38400 -t 4532 -C "serial_speed=38400,stop_bits=2,rts_state=ON,dtr_state=OFF,serial_handshake=None"
~~~

## Bonus: [PE1BZF](https://www.qrz.com/db/pe1bzf) magic batch file

William PE1BZF was kind enough to improve things up and provide a menu-based system to configure different satellites. Ensure to change the `COMPORT` to your respective COM port. Check that out:

~~~
@echo off
setlocal

REM ### CONFIG COM-PORT
set COMPORT=COM8

REM ### BAUDRATE CAT FT-991
mode %COMPORT% BAUD=38400 PARITY=n DATA=8 > NUL


:menu
cls
echo Choose one of the following Satellites:
echo 1. ISS
echo 2. AO-7
echo 3. AO-27
echo 4. AO-73 (FUNCUBE-1)
echo 5. AO-91 (FOX-1B)
echo 6. AO-95 (FOX-1C)
echo 7. Stop en restore settings
set /p choice=Choose:

if "%choice%"=="1" goto ISS
if "%choice%"=="2" goto AO-7
if "%choice%"=="3" goto AO-27
if "%choice%"=="4" goto AO-73
if "%choice%"=="5" goto AO-91
if "%choice%"=="6" goto AO-95
if "%choice%"=="7" goto stop
goto invalid

:ISS
REM config for ISS
REM EX=display color SQ=squelch off FA=VFO-A MD=modulation CT=ctss CN=tone PC=power output
set CAT=EX0062;SQ0000;FA145990000;MD0B;CT02;CN00000;PC040;AB;FA437800000;MD0B;CT00;PC015;
goto gpredict

:AO-7
REM config for AO-7
set CAT=EX0063;SQ0000;FA145950000;MD02;CT02;CN00000;PC040;AB;FA435130000;MD02;CT00;PC015;
goto gpredict

:AO-27
REM config for AO-27
set CAT=EX0064;SQ0000;FA145990000;MD0B;CT02;CN00000;PC040;AB;FA437800000;MD0B;CT00;PC015;
goto gpredict

:AO-73
REM config for AO-73
set CAT=EX0065;SQ0000;FA145950000;MD02;CT02;CN00000;PC040;AB;FA435130000;MD02;CT00;PC015;
goto gpredict

:AO-91
REM config for AO-91
set CAT=EX0066;SQ0000;FA145960000;MD0B;CT02;CN00000;PC040;AB;FA435250000;MD0B;CT00;PC015;
goto gpredict

:AO-95
REM config for AO-95
set CAT=EX0060;SQ0000;FA145920000;MD0B;CT02;CN00000;PC040;AB;FA435300000;MD0B;CT00;PC015;
goto gpredict

:gpredict

REM prevent multiple rigctld and gpredict instancies

set RIG_EXE=rigctld.exe
 tasklist /fi "imagename eq %RIG_EXE%" | find /i "%RIG_EXE%" > nul
 if not errorlevel 1 (
    echo %RIG_EXE% still running.
    taskkill /f /im %RIG_EXE%
    goto next
 ) else (
    goto next
 )

:next

 set PREDICT_EXE=gpredict.exe
 tasklist /fi "imagename eq %PREDICT_EXE%" | find /i "%PREDICT_EXE%" > nul
 if not errorlevel 1 (
    echo %PREDICT_EXE% still running.
    taskkill /f /im %PREDICT_EXE%
 ) else (
    goto fireup
 )

:fireup
echo| set /p="%CAT%"> %COMPORT%
start C:\Ham\gpredict\gpredict.exe
start C:\Ham\gpredict\hamlib\bin\rigctld.exe -v -r %COMPORT% -m 1035 -s 38400 -t 4532 -C "serial_speed=38400,stop_bits=2,rts_state=ON,dtr_state=OFF,serial_handshake=None"
goto menu

:invalid
echo Wrong. Try 1 - 7.
goto menu

:stop

REM Cleanup before exit
 
 set RIG_EXE=rigctld.exe
 tasklist /fi "imagename eq %RIG_EXE%" | find /i "%RIG_EXE%" > nul
 if not errorlevel 1 (
    echo %RIG_EXE% still running.
    taskkill /f /im %RIG_EXE%
    goto nextone
 ) else (
    goto menu
 )

:nextone

 set PREDICT_EXE=gpredict.exe
 tasklist /fi "imagename eq %PREDICT_EXE%" | find /i "%PREDICT_EXE%" > nul
 if not errorlevel 1 (
    echo %PREDICT_EXE% still running.
    taskkill /f /im %PREDICT_EXE%
 ) else (
    goto wrapup
 )


:wrapup

REM Restore settings
set CAT=EX0060;SQ0005;FA145300000;MD0B;CT00;PC015;AB;
echo| set /p="%CAT%"> %COMPORT%
start C:\Ham\gpredict\hamlib\bin\rigctld.exe -v -r %COMPORT% -m 1035 -s 38400 -t 4532 -C "serial_speed=38400,stop_bits=2,rts_state=ON,dtr_state=OFF,serial_handshake=None"
taskkill /f /im %RIG_EXE%


endlocal
~~~

Enjoy!

73 de PY2RAF.

![](https://rf3.org:8443/q/wink-gpredict.png)

## [Back to Home](/rfrht/FT-991A/wiki/)