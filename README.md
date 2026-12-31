# NaviLink Duo: Cardputer GNSS + Serial Breakout Board, with demo code for an I2C decoder for GNSS/GPS Module + Adafruit Quad Encoder Board

<img width="576" height="768" alt="NavilinkDuoonZero" src="https://github.com/user-attachments/assets/8349df2d-1a88-494f-a960-97f50e974b97" />

The **NaviLink Duo** is an open-source hardware expansion board and accompanying software demo designed for the M5Stack Cardputer ADV and Zero models. The board integrates a GNSS/GPS module, has Qwiic ports for external quad-rotary encoder support, and has dual serial breakouts, making it a highly capable tool for amateur radio operators and hardware hackers. 

The board breaks out two serial ports. The first is the hardware-based UART functionality built into the Cardputer itself. This port is wired to two separate physical ports in parallel (one 3.5mm jack, in parallel with a Mini DIN-8 jack wired to be compatible with Yaesu amateur radio serial ports). The second serial port is wired to the Cardputer's SPI CS (TX) and MISO (RX) pins—driven via the ESP32-S3 hardware GPIO Matrix (`Serial2`) on the Cardputer ADV, and via a crystal-timed real-time software UART transceiver on the Cardputer Zero. This second serial channel is also wired in parallel to 3.5mm and Mini DIN-8 jacks, similar to the primary UART serial port.

> **Important Usage Note:** The provided application code is strictly a sample intended for development, demonstration, and testing purposes. The NaviLink Duo is a versatile hardware platform, and developers are encouraged to use the board as a foundation for building their own custom projects and applications!

## Hardware Features (NaviLink Duo Board)

-   **Core GNSS:** Powered by the u-blox SAM-M8Q-0 module communicating over I2C at address `0x42`. 
-   **Power Efficiency:** Maximum current draw is approximately 31mA @ 5V during GNSS acquisition.
-   **Compatibility:** The board is compatible with both the Cardputer ADV and Cardputer Zero.
-   **Architecture Constraint:** The Raspberry Pi used in the Cardputer Zero offers less flexibility for reassigning pins to a second serial port compared to the simpler GPIO Matrix pin redefinitions of the Arduino-based ADV, requiring a dedicated real-time software transceiver on the Zero for Port 2.
-   **Connectivity:** Features a 14-pin right-angle pin header (H1) for the main interface.
-   **Expansion:** Includes dedicated 3.3V I2C headers for attaching rotary encoders.
-   **Serial Jacks:** Equipped with 3.5mm TRS jacks and 8-pin MiniDIN jacks, wired in parallel. **NOTE**: All signals MUST be 3.3V, not 5V (TTL) or ±12V (standard RS-232). The user is responsible for implementing level conversion circuitry externally.
-   **Radio Integration:** The Mini DIN-8 connectors are specifically wired for Yaesu ACC ports. **NOTE**: All signals MUST be 3.3V, not 5V (TTL) or ±12V (standard RS-232). The user is responsible for implementing level conversion circuitry externally.
-   **Pin Mapping Warning:** Pin numbers for the MiniDIN connectors differ between the Yaesu standard and the physical DIN-802 datasheet normally used for other purposes.
-   **Power Regulation:** Utilizes an onboard 3.3V LDO regulator (LP2985-33DBVR).
-   **RTC/Data Backup:** Supports an optional rechargeable lithium-manganese ML1220 backup battery with a 3V maximum. 
-   **Battery Safety:** Users must absolutely not use a 3.6V lithium-ion battery.
-   **Acquisition Speed:** The backup battery is not strictly required for operation, but without it, cold-start GNSS acquisition times will be longer because ephemeral satellite data will not be retained.
-   **Charge Control:** The board provides a 1.7mA charge rate to the battery, and users can cut jumper JP1 to stop the battery from charging entirely.
-   **Visual Indicators:** Features onboard LEDs for Power and PPS (Pulse Per Second) indication. 
-   **LED Routing:** Includes a jumper-selectable header to route the PPS signal to an offboard LED if desired. This is useful if the PPS LED must be externally visible in an enclosure.
-   A peg-alignment hole is included near the front edge of the board to allow structural support in 3D-printed enclosures.

## Software Features - Cardputer ADV Version (GNSS/Encoder Arduino Sample Development Code)

-   **Multi-Constellation GNSS & Sky View:** Live GNSS satellite status, HDOP/SBAS (WAAS) indicators, dynamic SNR signal bar charts, and a polar sky radar map tracking GPS, GLONASS, Galileo, and BeiDou constellations by shape.
-   **Geodesy & Position Formats:** Live calculation of 6-character Amateur Radio Maidenhead grid squares, WGS84 Decimal Degrees (DD), Degrees Minutes Seconds (DMS), and 1-meter precision Military Grid Reference System (MGRS) coordinates.
-   **Two-Stage RTC Synchronization:** Syncs the Cardputer ADV's internal ESP32 POSIX clock from GNSS Battery-Backed RAM (BBR) on warm boot, followed by a precision atomic time correction upon 3D satellite lock.
-   **Encoder Sandbox & Audio Synthesis:** Interactive 4-dial rotary and pushbutton testing indicators for the Adafruit Seesaw I2C Quad Encoder (`0x49`), complete with dual-tone DTMF tactile audio feedback and musical status alerts.
-   **Full-Duplex Dual Serial Monitor & 1 Hz PPS TX Beacon:** Displays incoming 8N1 RX traffic on both ports (`UART1` on `G15` RX / `G13` TX; `UART2` on `G39` MISO RX / `G5` CS TX) with independent per-port baud rate selection (`4800` to `115200` baud via Encoders `0` & `3` or keys `1` & `2`). Pressing `T` toggles an optional $1\text{ Hz}$ transmit beacon (`"NaviLink Duo Serial Port x - HH:MM:SS"`) across both ports—phase-locked to the GNSS 1PPS rollover once GPS time sync is established and accompanied by a $1000\text{ Hz}$ audio pip (OFF by default).
-   **Shared Internal I2C & Hot-Swap Support:** Communicates via `M5.In_I2C` (`GPIO 8/9`) alongside the ADV's onboard keyboard and audio codec, with live hot-swap detection and state recovery for the GNSS module and/or Qwiic encoder expansion modules (Note: the 14-pin header is NOT hot-swappable on Cardputer Zero).
-   **Educational Reference Codebase:** Thoroughly documented inline with embedded C++, geodetic math, and hardware crossbar explanations.
-   See the version release notes for full feature descriptions.

## Software Features - Cardputer ADV Version (I2C Bus Scanner Arduino Sample Development Code)

-   The I2C bus scanner is a diagnostic tool to help identify any I2C devices currently attached to the Cardputer ADV.
-   The NaviLink Duo board is NOT required for operation. However, when it IS attached, the GNSS module should appear, as well as any externally connected devices (like encoders) attached to the Qwiic connectors.
-   DTMF tones will sound when a device initially connects, and again when it disconnects.

## Software Features - Cardputer Zero Version (GNSS/Encoder Pi Sample Development Code)

-   **Full Feature Parity on ARM64 Linux:** Provides equivalent 6-screen diagnostic, geodetic (Maidenhead, DD, DMS, MGRS), quad-encoder, and full-duplex dual serial functionality to the Cardputer ADV version, rendered natively to the Cardputer Zero's `320x170` RGB565 `/dev/fb0` Linux framebuffer.
-   **Dual Clock Synchronization:** Syncs both the Debian Linux system clock (`CLOCK_REALTIME`) and the Cardputer Zero's onboard `RX8130CE` hardware RTC (`/dev/rtc0`) to GNSS time.
-   **Hardware + Real-Time Software Dual UART (`4800`–`115200` Baud):** Pairs Linux hardware `UART1` (`/dev/ttyS0` on J1/J2) with a crystal-timed (`cntvct_el0`), windowed-duty-cycle Core-3 `SCHED_FIFO` software transceiver for `UART2` (`GPIO9` MISO RX / `GPIO7` CS TX on J3/J4), including independent per-port RX/TX baud rates and the `T`-key toggleable $1\text{ Hz}$ PPS-synchronized serial transmit beacon + ALSA audio beep.
-   **Native `APPLaunch` Carousel Integration:** Includes one-step `install.sh` / `uninstall.sh` scripts, automatic 5V Grove/EXT rail power control, seamless PipeWire-to-ALSA speaker handoff, and a 2-second `ESC` (keep 5V rails on) or `Shift + ESC` (power off 5V rails) exit hold to return cleanly to the HOME launcher.
-   **Hardware Warning:** The Cardputer Zero specifically warns against hot-plugging/removal of 14-pin expansion bus boards while powered on! Always power down the Cardputer Zero before attaching or removing the NaviLink Duo board.
-   See the Cardputer Zero `README.md` and version release notes for full setup and architectural details.

## License & Credits

-   **Author / Hardware Developer:** Jody Herperger, VE5SAR  
-   **AI Assistant:** Google Gemini (Code generation, Linux porting, & logic structuring)  
-   **License:** MIT License  

*This project is open-source. You are free to use, modify, and distribute this software and hardware design in your own projects. Please retain the author attribution in derivative works.*

<img width="576" height="768" alt="IMG_1179" src="https://github.com/user-attachments/assets/ce3254c2-6017-48be-bb55-012b9679b76e" />
<img width="1365" height="719" alt="image" src="https://github.com/user-attachments/assets/3cff0b69-59aa-4186-a3b4-589c6dffaad5" />
<img width="1586" height="346" alt="image" src="https://github.com/user-attachments/assets/7884c335-3934-4214-8883-067479a01315" />

<img width="257" height="166" alt="image" src="https://github.com/user-attachments/assets/beeb3691-f4f4-4c6b-ac18-69902f75bce3" />
<img width="257" height="166" alt="image" src="https://github.com/user-attachments/assets/e29e72d8-9d07-45a4-af5b-e6be3f82235a" />
<img width="257" height="166" alt="image" src="https://github.com/user-attachments/assets/0a8c6f83-10e0-4ab1-9bcc-06c921e5f44d" />
<img width="257" height="166" alt="IMG_1347" src="https://github.com/user-attachments/assets/3ef58e0c-2c8b-4d2d-9c95-f74885b43d41" />
<img width="257" height="166" alt="image" src="https://github.com/user-attachments/assets/464fde28-276e-473c-908e-6a8fbdb58712" />
<img width="257" height="166" alt="image" src="https://github.com/user-attachments/assets/5aae297d-fee7-4f1f-9640-137c012a6bea" />




