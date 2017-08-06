# W1209 NTC Sensor

ADC6 [digits]|Temp [°C]|R_NTC [k]
-|-|-
11233|-10.0|44.1
10384|-5.0|34.6
9506|0.0|21.6
7761|10.0|18.1
6191|20.0|12.2
5471|25.0|10.0
4816|30.0|8.33
3685|40.0|5.83
2817|50.0|4.18
2160|60.0|3.05
1648|70.0|2.25
1280|80.0|1.69
991|90.0|1.31
767|100.0|1.00
608|110.0|0.792

The values were acquired with a 10k, and a 50k trimmer using an unmodified W1209, one with the program below, and an Ohm meter.
 
```
\ W1209 measures U with Q12.4 LPF U = adc + U - U/16
NVM
VARIABLE U
: adc   ( -- n )
  6 ADC! ADC@ 0 ADC!
;
: lpf   ( n -- n )
  U @ DUP 16 / - + DUP U !
;
: measure   ( -- )
  adc lpf .
;
: start   ( -- )
   0 U !
   [ ' measure ] LITERAL BG !
;
' start 'BOOT !
RAM
```
