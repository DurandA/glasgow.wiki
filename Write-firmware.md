## Fix corrupt firmware

Erase FX2 EEPROM from a Raspberry Pi using [`eeprog`](https://www.richud.com/wiki/Rasberry_Pi_I2C_EEPROM_Program#eeprog):

```sh
git clone git://git.kernel.org/pub/scm/utils/i2c-tools/i2c-tools.git
make EXTRA="eeprog"
cat /dev/zero | ./eeprog -16 -w 0 /dev/i2c-1 0x51
```

Load bootloader and erase the EEPROM using `libfx2`:

```sh
fx2tool --bootloader load venv/lib/python3.8/site-packages/fx2/boot-cypress.ihex
fx2tool write_eeprom -f paddedFile.bin
```

Write factory data

```sh
glasgow factory --rev C1 --force
```

Write firmware

```sh
glasgow flash --firmware firmware/glasgow.ihex
```

## Run firmware without writing it

```sh
fx2tool -d 20b7:9db1 load firmware/glasgow.ihex
```