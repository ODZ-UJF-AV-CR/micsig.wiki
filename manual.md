# V garazi
* Zkontrolovat cas kamery UTC
* Zkontrolovat cas osciloskopu UTC
* Prepojit napajeni pristroju na menic
# Jedeme k bource
* Tablet rozdelime na dve obrazovky
  * vlevo Realtime ligthning [blitzortung](https://www.lightningmaps.org/?lang=cz#m=oss;t=3;s=0;o=0;b=;ts=0;z=7;y=49.1961;x=16.4795;d=2;dl=2;dc=0;)
  * vpravo windy Radar [windy](https://www.windy.com/-Weather-radar-radar?radar,49.486,15.743,7)
  * na palubnim pocitaci navigace pres Android Auto
# Po zaparkovani
* Vypnout měnič
* Zapnout RT
* Zapnout Meteostanici
* Zapnout osciloskop
  * 100 ms/div, 20 - 100 mV/div (podle vzdalenosti od bourky a ruseni)
  * Pretrigger 200 ms
  * Trigger PulseWidth, Negative, > 45 us
  * Ulozit jeden prubeh Save, Local, BIN, Save
* Spustit notebook (user:car, password: jakou u ostatnich NTB)
* spustit skript  
`cd ~/git/micsig`  
`./micsig.py | tee jmenobourky.csv`
* spustit [kameru](https://www.krontech.ca/store/Chronos-1-4-high-speed-camera-p92268927) (musí se vytemperovat na stabilní teplotu)
  * Zaostrit na nekonecno
  * nastavit clonu na tmavy obrazek - podle náhledu v kameře (Shutter je potřeba mít nastavený zhruba uprostřed rozsahu)
  * Record Settings/Record Length 1 s
  * 1280x360 3030 fps
  * Record Settings/Trigger Delay/Pre-trigger 0.1999 s, Post-trigger 0.7998 s
  * Trigger/IO Settings/Trigger BNC, Record End Trigger
  * Trigger Treshold 2.5 V 

# Po bource
* pockat na miste alespon 45 minut
# Pred odjezdem
* Zastavit script
* Vypnout meteostanici
* Vypnout RT
# Zpatky na ODZ
* Meteostanici pred rozsroubovanim a vyjmutim SDcard osusit
* Nahrat pres wifi data na kapybaru z
  * http://147.231.24.74/ (RT#2)
  * http://147.231.24.75/ (RT#3)
  * ~/git/micsig/jmenobourky.csv
  * z SDcard kamery
  * z SDcard meteostanice
  * z oscyloskopu
    * musi se prepnout do modu prenaseni souboru Domecek, Settings, USB, USB Storrage Device
    * Pro smazani dat Domecek, Files, BIN, Select, Delete a to same s Picture
* Vzdy po prenosu lokalni data smazat
* Smazat data z RT
  * ssh root@147.231.24.74 (password: 2016-1)
  * rm /opt/data/data.dbf
* Vypnout RT
* Vypnout Osciloskop
* Vypnout Kameru
* Vypnout Notebook
* Prepojit napajeni pristroju z menice na 230 V


