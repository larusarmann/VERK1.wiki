# Tenglar á myndbönd

# tenglar á kóðaskrár í geymslunni

[5.1](https://github.com/larusarmann/VERK1/tree-save/master/5.1.ino)

[5.2](https://github.com/larusarmann/VERK1/blob/master/5.2.ino)

[5.3](https://github.com/larusarmann/VERK1/blob/master/5.3.ino)

[5.4](https://github.com/larusarmann/VERK1/blob/master/5.4.ino)



# Svör við spurningum
## 5.1 Pushbutton (Digital Input) (2%)

### Hverju myndi það breyta ef við myndum tengja viðnám fyrir hnappinn í 5V í staðinn fyrir jörð (GND)? 
- ljósið kviknar, og það slökknar ekki fyrr enn að ég aftengi rafmagnið. áður að ég breytti var það slökkt og kvikknaði þegar var ýtt á takkan

### Afhverju þarf pinni 2 að vera tengdur við jörð?
- Pinni 2 er tengdur við viðnám í jörð. Þeger ýtt er á takkan munu rofarnir tengjast sem gerir það kleift að tengja pinna 2 við 5V.

## 5.2 Potentiometer (Analog Input)(2%)

### Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
- Analog to Digital Converter er mjög gagnlegur eiginleiki sem breytir hliðstæðum spennu á pinna í stafrænt númer. Með því að breyta úr analog yfir í digital getum við byrjað að nota rafeindatækni til að tengja við analog.

### Hvað gerist ef við tengjum digital skynjara við analog pinna?
- Takki er digital skynjari, Potentiometerið er lika einhvern vegin digital skynjari en getur farið frá 0-5v. Takkin getur verið bara 0v eða 5v, Ekkert a milli

## 5.3 Using the Serial Monitor (1%)

### Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?
- Serial.begin er notað til að stilla hraðan á arduinoinum í bits, 9600 bits á sek.

## 5.4 Photoresistor (Analog Input) (1%) - Þarf ekki að tengja

### Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
-  1.9 - stendur fyrir pinna 9. analogWrite breytan hefur gildin til að skrifa niður í PMW format 0-255. map() virkar þannig út að lesa sensorValue-ið og minnka 0-1023 til 0, 255, ef til vill.

