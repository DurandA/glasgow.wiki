## Fix corrupt firmware

Erase FX2 EEPROM from a Raspberry Pi using [`eeprog`](https://www.richud.com/wiki/Rasberry_Pi_I2C_EEPROM_Program#eeprog):

```sh
git clone git://git.kernel.org/pub/scm/utils/i2c-tools/i2c-tools.git
make EXTRA="eeprog"
cat /dev/zero | ./eeprog -16 -w 0 /dev/i2c-1 0x51
```