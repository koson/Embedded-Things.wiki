คำสั่งสำหรับ avrdude 
<pre>
d:\Arduino\hardware\tools\avr\bin\avrdude "-Cd:\Arduino\hardware\tools\avr/etc/avrdude.conf" -v 
   -patmega328p -cstk500v1 -PCOM6 -b19200  -U lfuse:w:0x6E:m
</pre>

##Reference:
http://eleccelerator.com/fusecalc/fusecalc.php?chip=atmega328p