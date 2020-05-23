# V garazi
* Prepojit na menic
* Zkontrolovat cas kamery
* Zkontrolovat cas osciloskopu
* Prepojit na menic
# Jedeme k bource
* Tablet rozdelime na dve obrazovky
  * vlevo Realtime ligthning [blitzortung](https://www.lightningmaps.org/?lang=cz#m=oss;t=3;s=0;o=0;b=;ts=0;z=7;y=49.1961;x=16.4795;d=2;dl=2;dc=0;)
  * vpravo windy Radar [windy](https://www.windy.com/-Weather-radar-radar?radar,49.486,15.743,7)
  * na palubnim pocitaci navigace pre Android Auto
# Po zaparkovani
* Zapnout RT
* Zapnout Meteostanici
* Zapnout osciloskop
  * Trigger PulseWidth, Negative, > 45 us
  * Ulozit jeden prubeh Save, Local, BIN, Save
* Spustit notebook (user:car, password: medved)
* spustit skript
`cd ~/git/micsig`  
`micsig.py | tee jmenobourky.csv`

 
