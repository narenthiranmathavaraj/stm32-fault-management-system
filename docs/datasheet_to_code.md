# Datasheet -> code

One row per register field / timing / command actually used. Cite document + page + the
function in this repo. Page / section and revision columns are left blank to fill in.

| Device / block | Document (rev) | Page / section | Register / field / command | Value used | Why | Code |
|---|---|---|---|---|---|---|
| **TMP108** | TI TMP108 datasheet |  9   | I2C address | `0x48` | Address set by ADD0 strapping; matches `platform/f4_bringup.repl` | `tmp108.h` `TMP108_ADDR` |
| TMP108 | |12| Pointer register | `0x00` = temp, `0x01` = config | First byte of every write selects the register; pointer persists after STOP, so write-pointer + STOP + read works | `tmp108.c:15-22` `tmp108_read_raw` |
| TMP108 | | 13| Temperature format / LSB | 12-bit two's complement, left-justified in 16 bits, 0.0625 °C/LSB | MSB first; cast to `int16_t` then `>> 4` keeps sign; `x 125 / 2` = 62.5 mC/LSB, integer only (FPU unused) | `tmp108.c:26`, `tmp108.c:42` |
| TMP108 | | 12-13| Config register (16-bit, MSB first) | `0x2210` = MSB `0x22`, LSB `0x10` | Power-on default: M1:M0 = `10` continuous conversion (bits 9:8), HYS = `01` 1 °C (bits 5:4), CR1:CR0 bits 13:12 conversion rate (confirm) | `tmp108.h`, `tmp108.c:7-11` `tmp108_init` |
| TMP108 | | 14 | HYS1:HYS0 hysteresis | `01` = 1 °C (default) | Only affects ALERT comparator mode; firmware polls and does its own thresholds | `tmp108.h` (in `0x10`) |
| TMP108 | | 11| Shutdown: M1:M0 = `00` | clear `TMP108_CR_M1 \| TMP108_CR_M0` in MSB | Low-power mode. **Bug:** `i2c_write(..., config_data, 1)` sends only the pointer; must send 3 bytes | `tmp108.c:47-59` (bug at `:54`) |
| **I2C1** | RM0090 I2C |274 | GPIO PB6 SCL / PB7 SDA | AF4, open-drain, fast, pull-up | Open-drain is required for a wired-AND bus; internal pull-ups too weak for real HW (use external 4.7 kΩ) | `i2c.c:15-27` `i2c_gpio_init` |
| I2C1 | | 855| CR1.SWRST | pulse 1 then 0, with PE = 0 | Clears stuck BUSY / internal state; wipes CR2/CCR/TRISE so timing is written after | `i2c.c:35-37` |
| I2C1 | |857,865,866 | CR2.FREQ / CCR / TRISE | `16` / `80` / `17` | PCLK1 = 16 MHz (HSI); std mode 100 kHz: CCR = 16 MHz / (2 x 100 kHz); TRISE = 1000 ns rise -> FREQ + 1. Written while PE = 0 | `i2c.c:40-42` |
| I2C1 | |855 | CR1 START / STOP | set bits | START waits for SB; STOP after last byte or in error path | `i2c.c:72`, `:106`, `:115`, `:128`, `:150`, `:164` |
| I2C1 | | 860| SR1.SB cleared by read SR1 + write DR | DR = `addr << 1 \| rw` | Writing address byte clears SB | `i2c.c:69-76` `addr_phase` |
| I2C1 | | 863| SR1.ADDR cleared by read SR1 then SR2 | read sequence | SCL is stretched while ADDR = 1; clearing it starts the data phase | `i2c.c:78-82` `clear_addr` |
| I2C1 | | 865| CR1.ACK / CR1.POS | ACK = 1 default; POS = 1 only for 2-byte read, set before START | Master must NACK the last read byte; POS makes ACK apply to the next byte (2-byte case). Restored after every read/error | `i2c.c:85-96`, `:99-134` `rx_phase` |
| I2C1 | |845,846 | 1 / 2 / N byte receive sequences | per RM0090 | NACK + STOP timing differs per length on F4 I2C v1. Check 2-byte order vs RM (ACK cleared after BTF here) | `i2c.c:103-132` |
| I2C1 | | 862| SR1 TXE / RXNE / BTF | polled | TXE: load next byte; BTF: last byte fully shifted and ACKed before STOP / repeated START | `i2c.c:137-145` `tx_phase` |
| I2C1 | | 861| SR1.AF (ack failure) | checked every poll, cleared in `bus_fail` | Slave NACK -> `ERR_NACK`; missing TMP108 detected here | `i2c.c:58-66` `wait_sr1`, `:148-154` `bus_fail` |
| **SPI1** | RM0090 SPI | 274| GPIO PA5 SCK / PA6 MISO / PA7 MOSI | AF5, push-pull, high speed, no pull | SPI1 alternate function mapping | `spi.c:39-83` `spi_gpio_init` |
| SPI1 | | 269| CS on PA4 (GPIO) | BSRR set high first, then output mode | Avoid low glitch at init; atomic BSRR for CS low/high | `spi.c:11-37` |
| SPI1 | | 911| CR1: MSTR, SSM, SSI | 1, 1, 1 | Master; software NSS with SSI = 1 avoids mode fault (MODF) | `spi.c:126-128` |
| SPI1 | | 911| CR1: CPOL / CPHA | 1 / 1 (mode 3) | LSM6DSO supports modes 0 and 3 | `spi.c:131-136`, `main.c:54-59` |
| SPI1 | | 911| CR1.BR[2:0] | `011` = f_PCLK2 / 16 | 16 MHz / 16 = 1 MHz SCK, below LSM6DSO 10 MHz max | `spi.c:139` |
| SPI1 | | 911| CR1 DFF / LSBFIRST / BIDIMODE | 0 / 0 / 0 | 8-bit, MSB first, full duplex. CR1 built in a local and written once with SPE = 0 | `spi.c:123-147` |
| SPI1 | | 914| SR TXE / RXNE / BSY, DR | polled; 8-bit volatile DR access | Always read DR (avoids OVR); wait BSY = 0 before CS high. **Bug:** timeout `return` before `goto cleanup` leaves CS low | `spi.c:153-234` |
| **LSM6DSO** | ST LSM6DSO datasheet | 18| SPI command byte | bit 7 = R/W (1 = read), bits 6:0 = address | First byte of each transfer; first RX byte is garbage | `lsm6dso.c:13`, `:36` |
| LSM6DSO | | 39| WHO_AM_I (`0x0F`) | expect `0x6C` | Validates wiring, CS, SPI mode, speed | `lsm6dso.c:7-22` `lsm6dso_init` |
| LSM6DSO | |49 | CTRL1_XL (`0x10`) | `0x40` = ODR 104 Hz, FS +-2 g | Matches 100 Hz IMU task | `main.c:531-534` |
| LSM6DSO | | 67| OUTX_L_A..OUTZ_H_A (`0x28`-`0x2D`) burst | 7-byte transfer from `0xA8` | Auto-increment (CTRL3_C.IF_INC, default on); little-endian int16 per axis | `lsm6dso.c:31-50` |
| LSM6DSO | | 49| Sensitivity at +-2 g | 0.061 mg/LSB = 125 / 2048 | Integer conversion with symmetric rounding | `lsm6dso.c:25-29` `raw_to_mg` |
| **TIM2 / fan** | RM0090 TIM2-5, STM32F407 datasheet (AF table) | 274| PA0 = TIM2_CH1 | MODER = AF, AF1, push-pull, OSPEED = very high | AF table maps PA0 AF1 to TIM2_CH1. Low speed would be enough for ~1 kHz PWM (less EMI) | `fan.c:15-27` |
| TIM2 | |624 | CR1.CEN | 0 during config, 1 at end | Avoid glitch pulses / counter above new ARR while reconfiguring | `fan.c:30`, `fan.c:57` |
| TIM2 | |638,639 | PSC / ARR | `83` / `999` | Assumes 84 MHz timer clock -> 1 MHz tick -> 1 kHz PWM. **Actual clock is HSI 16 MHz -> ~190 Hz** | `fan.c:4-5`, `:33-34` |
| TIM2 | | 624| CR1 DIR / CMS | 0 / `00` (reset) | Edge-aligned up-counting: 0 -> ARR, update on overflow | (not written) |
| TIM2 | |632 | CCMR1.OC1M / OC1PE | `110` PWM mode 1 / 1 | Output high while CNT < CCR1; CCR1 preload so duty changes apply at next period | `fan.c:40-45` |
| TIM2 | | 639| CCR1 | `(ARR + 1) x duty / 100` | duty = CCR1 / (ARR + 1); 100 % -> CCR1 = 1000 > ARR = always high | `fan.c:37`, `fan_set_duty` `fan.c:62-68` |
| TIM2 | | 636| CCER.CC1E | 1 | Connects channel 1 output to the pin | `fan.c:48` |
| TIM2 | | 624| CR1.ARPE | 1 | ARR buffered; new period applies at update event | `fan.c:51` |
| TIM2 | |631 | EGR.UG | write 1 | Load PSC/ARR/CCR1 preload into active registers, reset CNT before start | `fan.c:54` |

## Datasheet links

<!-- fill in: TMP108, LSM6DSO, RM0090, STM32F407 datasheet (AF table) -->
- [TMP108 Datasheet](https://www.ti.com/lit/ds/symlink/tmp108.pdf?ts=1796643127571&ref_url=https%253A%252F%252Fwww.google.com%252F#page=13.49)
- [RM0090](https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=839.51)
- [LSM6DSO Datasheet](https://www.st.com/resource/en/datasheet/lsm6dso.pdf)
