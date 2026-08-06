# BOM validation record

Status: **component selection complete; J5 no-post footprint assigned; release checks remain**  
Updated: 2026-08-02  
Manufacturing target: JLCPCB SMT assembly  
Source design: `PCB/PCB.kicad_sch` and `PCB/PCB.kicad_pcb`

## Delivered files

- `jlcpcb_bom_final.csv` is the clean four-column JLCPCB assembly import. It contains every populated on-board reference and expands every reference range into explicit designators.
- `jlcpcb_bom_draft.csv` is the engineering master with manufacturer, exact MPN, procurement status, validation status, and selection rationale.
- TP1-TP6 are bare copper PCB test pads and are intentionally absent from the JLC assembly import.
- BATT1 is an off-board user-procured battery assembly and is intentionally absent from the JLC assembly import.

## Selection completion

Every populated PCB component now has an exact manufacturer part number and LCSC/JLC catalog number. No generic or blank resistor/LED selections remain.

- D1 and D3: LITEON LTST-C191KRKT, C125099, red 0603.
- D2: LITEON LTST-C191KFKT, C160478, orange 0603.
- D4: LITEON LTST-C193TGKT-5A, C12065, true emerald-green 0603.
- All resistors are exact 1% 0603 or 0805 parts matching the live schematic footprints. Ratings are at least 100mW for 0603 and 125mW for the 0805 R6, far above their calculated dissipation.
- R15 is an exact 10Mohm, 1% 0603 part. Keep the charge-amplifier summing node and R15/C11 area free of flux residue and contamination; board-surface leakage can dominate a 10Mohm path.

## Battery record

The user verified the Jauch `LP523450JU+PCM+JST PHR-3 70MM` cable pinout on 2026-08-02:

- J6 pin 1 = BAT+
- J6 pin 2 = TS/NTC
- J6 pin 3 = GND

This closes the connector pin-order blocker. The pack is a protected one-cell Li-polymer assembly: 3.7V nominal, 4.2V charging voltage, 1000mAh typical/950mAh minimum, and 1A maximum charge/discharge. R9 = 1.78kohm sets the BQ24074 charge current to approximately 500mA, below the pack's 1A maximum.

The exact resistance-versus-temperature curve of the pack's NTC remains a functional release check unless it was included in the user's pinout verification. It must produce the intended BQ24074 TS voltage window over the permitted charging-temperature range; a correct middle-wire assignment alone does not prove this.

## J5 selected JLC version

J5 is now selected as Samtec `FTSH-105-01-L-DV-K-P-TR`, JLC `C2932107`.

- The absence of `-A` means this version has no alignment posts and requires no NPTH alignment holes.
- `-P` adds the pick-and-place pad required for automated handling.
- `-TR` is tape-and-reel packaging.
- The exact JLC CAD land pattern is imported and assigned as `Piezo_Audio:Samtec_FTSH-105-01-L-DV-K-P-TR` in both the schematic and PCB.
- Its ten SMT pads are 2.00mm x 0.574mm on 1.27mm pitch, with 5.08mm between the two pad-row centerlines.

This replacement removes the eight hole-clearance errors caused by the former C21318670 alignment-post footprint while preserving the J5 electrical pin numbering and nets.

## LED-current validation

- D1 with R30 = 2.2kohm: approximately `(3.3V - 2.0V) / 2.2kohm = 0.59mA`.
- D2 and D3 with R32/R33 = 1kohm: approximately `1.3mA` each from a 3.3V GPIO.
- D4 with R34 = 1.5kohm and 2.8V typical Vf: approximately 0.3mA at 3.3V and about 1.1mA at 4.4V, below its 5mA rating.

These currents are deliberately modest for a battery device. Verify brightness and light-pipe/enclosure visibility on the first assembled prototype.

## Parts already electrically qualified

- U1 STM32H755ZIT6: exact LQFP144 MCU with the configured SDMMC1, USB FS, ADC, GPIO, and SWO resources.
- U2 BQ24074RGTR: exact RGT 3mm x 3mm exposed-pad single-cell PowerPath charger.
- U3 USBLC6-2SC6: exact SOT-23-6 two-line USB 2.0 ESD protector.
- U5 TPS63070RNMR with L1 XFL4020-152MEC and C7-C9 GRM21BC81C226ME44L: exact converter package, inductor, and TI-reference output capacitors.
- U6 OPA2376AIDR: exact dual SOIC-8 rail-to-rail op amp for the 3.3V charge-amplifier/ADC front end.
- U7 TPS259470ARPWR: exact RPW 2mm x 2mm eFuse for protected USB VBUS input.
- Y2 ECS-80-8-33-JGN-TR3 with C17/C18: 8MHz, 8pF-load crystal with 10pF C0G load capacitors; confirm HSE startup on prototypes.
- C11 is C0G/NP0 because it sets charge-amplifier gain. C13 may be X7R because it is an ADC filtering capacitor, not the charge-setting element.

## Remaining release checks

1. Confirm the battery NTC curve against the BQ24074 TS thresholds if that was not part of the completed battery verification.
2. Recheck JLC inventory and assembly eligibility at order time. U1, J1, FB1, and Y2 have previously shown zero or inconsistent stock; use JLC global sourcing/preorder or consign the exact MPN if necessary.
3. Generate the CPL from the final PCB, upload BOM+CPL to JLC, and inspect every placement, rotation, polarity, pin-1 marker, and unmatched-part warning in the JLC viewer.

## Sources checked

- ST STM32H755xI datasheet: https://www.st.com/resource/en/datasheet/stm32h755zi.pdf
- TI BQ24074 datasheet: https://www.ti.com/lit/ds/symlink/bq24074.pdf
- TI TPS63070 datasheet: https://www.ti.com/lit/ds/symlink/tps63070.pdf
- TI OPA2376 datasheet: https://www.ti.com/lit/ds/symlink/opa2376.pdf
- TI TPS25947 datasheet: https://www.ti.com/lit/ds/symlink/tps25947.pdf
- ST USBLC6-2 datasheet: https://www.st.com/resource/en/datasheet/usblc6-2.pdf
- Jauch LP523450JU datasheet: https://www.jauch.com/downloadfile/5bf529f04a63911ea283ee57b9c7f2385/lp523450ju.pdf
- Samtec FTSH-105-01-L-DV-K-P-TR: https://www.samtec.com/partnumber/ftsh-105-01-l-dv-k-p-tr
- JLC C2932107: https://jlcpcb.com/partdetail/Samtec-FTSH_105_01_L_DV_K_PTR/C2932107
- ECS crystal: https://ecsxtal.com/products/crystals/surface-mount-crystals/ecs-80-8-33-jgn-tr3/
- Coilcraft XFL4020-152: https://www.coilcraft.com/en-us/products/power/shielded-inductors/molded-inductor/xfl/xfl4020/xfl4020-152/

Stock is not a design specification and must be rechecked immediately before release.
