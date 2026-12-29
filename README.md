# GEO orbital average power (OAP) budget

This README explains how to calculate every field in the **GEO orbital average power budget** sheet, and how to calculate OAP for a payload when the bus is supplied by someone else.

- [1. What the budget answers](#1-what-the-budget-answers)
- [2. Which method to use](#2-which-method-to-use)
- [3. Inputs tab](#3-inputs-tab)
- [4. Loads tab](#4-loads-tab)
- [5. Power balance tab](#5-power-balance-tab)
- [6. Payload-only OAP](#6-payload-only-oap)
- [7. Common mistakes](#7-common-mistakes)
- [8. Assumptions and limits](#8-assumptions-and-limits)
- [9. Equation summary](#9-equation-summary)

---

## 1. What the budget answers

Orbital average power is the energy used or generated in one orbit, divided by the orbit period:

```
OAP = (energy in one orbit) / T = Σ(P_i × t_i) / T
```

A complete spacecraft budget answers three questions:

1. **Array power:** can the solar array run the loads and recharge the battery at the same time?
2. **Energy balance:** over a full orbit, is at least as much energy generated as used?
3. **Battery:** can the battery carry the eclipse load without exceeding its depth-of-discharge limit?

A design closes only if all three answers are yes, in every season, at end of life.

### Units

| Quantity | Unit |
|---|---|
| Power | W |
| Energy | Wh |
| Orbit, eclipse and sunlit time in the sheet | min (divide by 60 when calculating Wh) |
| Recharge time | h |
| Angles | deg (convert to radians inside trigonometric functions if your tool needs it) |

---

## 2. Which method to use

| You are responsible for | Use | You can calculate | You cannot calculate |
|---|---|---|---|
| The whole spacecraft | Sections 3 to 5 | Loads, array, battery, margins | - |
| The payload only | Section 6 | Payload OAP, peak, energy per orbit, eclipse energy | Array size, battery size, spacecraft margin |

---

## 3. Inputs tab

Yellow cells are inputs. Values marked "sample" are placeholders: replace them with your own data.

### 3.1 Orbit

| Field | Symbol | Cell | Value | How to get it |
|---|---|---|---|---|
| Earth gravitational parameter | μ | C3 | 398600.4418 km³/s² | Physical constant |
| Earth equatorial radius | Re | C4 | 6378.137 km | Physical constant |
| GEO semi-major axis | a | C5 | 42164.17 km | Earth radius + altitude: 6378.137 + 35786.03 |
| Penumbra allowance | Δt | C6 | 2.6 min | Added to the shadow time. The simple shadow model gives 69.4 min; 2.6 min raises it to the usual 72 min design value |

### 3.2 Solar array

| Field | Symbol | Cell | Sample | How to get it |
|---|---|---|---|---|
| Solar flux at 1 AU | S0 | C8 | 1361 W/m² | Mean solar constant |
| Total array area | A | C9 | 18 m² | Your design. Start with the "Minimum array area" result, then add margin |
| Packing and assembly factor | Id | C10 | 85% | Product of cell coverage, wiring, mismatch and shadowing factors |
| Cell efficiency, BOL | ηcell | C11 | 30% | Cell datasheet, at the reference temperature |
| Temperature coefficient | α | C12 | -0.002 /°C | Cell datasheet, see below |
| Operating temperature | Top | C13 | 60 °C | Thermal analysis |
| Reference temperature | Tref | C14 | 28 °C | Cell datasheet |
| Degradation per year | d | C15 | 1% | Radiation analysis for your orbit slot, coverglass and mission dates |
| Mission life | L | C16 | 15 years | Mission requirement |
| Tracking factor | kt | C17 | 1 | See below |

**Packing factor.** Multiply the individual factors:

```
Id = cell coverage × wiring × mismatch × shadowing
```

Do not include temperature, Sun angle or degradation, because the sheet applies those separately.

**Temperature coefficient.** The sheet needs a *relative* coefficient (fraction of power per °C). If the datasheet gives an absolute change in efficiency, divide it by the efficiency:

```
α = (change in efficiency per °C) / ηcell
Example: -0.06 percentage points per °C / 30 percentage points = -0.002 per °C
```

**Tracking factor.**

| Array type | kt | Area to enter |
|---|---|---|
| Wing with single-axis Sun tracking | 1 | Wing area |
| Spinning cylinder | 1/π = 0.318 | Full curved side area, π × diameter × height |

For a wing that rotates about the north-south axis, the remaining Sun angle is β, and the sheet applies cos β separately.

**If you have total end-of-life degradation instead of a yearly value:**

```
d = 1 - (P_EOL / P_BOL)^(1/L)
Example: 86% remaining after 15 years -> d = 1 - 0.86^(1/15) = 1.0% per year
```

### 3.3 Power path and battery

| Field | Symbol | Cell | Sample | Meaning |
|---|---|---|---|---|
| Array to load efficiency | ηsun | C19 | 93% | Losses from array to loads in sunlight |
| Charge path efficiency | ηchg | C20 | 95% | Losses from array to battery |
| Battery energy efficiency | ηbat | C21 | 95% | Energy out of the battery / energy put in |
| Discharge path efficiency | ηdis | C22 | 95% | Losses from battery to loads |
| Maximum depth of discharge | DoD | C23 | 75% | Largest share of capacity you allow to be used |
| Capacity left at end of life | kfade | C24 | 85% | End-of-life capacity / beginning-of-life capacity |
| Installed battery capacity | Cbat | C25 | 8500 Wh | Beginning-of-life energy capacity |
| Time allowed for recharge | trech | C26 | 12 h | Must be shorter than the sunlit time |

Each efficiency is power (or energy) out divided by power (or energy) in. For several stages in series, multiply them.

If the battery is specified in Ah:

```
Cbat (Wh) = capacity (Ah) × average discharge voltage (V)
```

Choosing `trech`: a shorter time needs a larger array, and a longer time leaves less reserve before the next eclipse. Also check that the charge current stays within the cell limit.

### 3.4 Margin

| Field | Symbol | Cell | Sample | Meaning |
|---|---|---|---|---|
| System margin on total load | m | C28 | 10% | Spacecraft-level margin, applied on top of each unit's contingency |

---

## 4. Loads tab

Use one row per unit, or group of identical units.

| Field | Column | Type | How to fill it |
|---|---|---|---|
| Unit | A | Input | Name |
| Qty | B | Input | Number of units **powered on**. Leave out cold spares |
| Power each (W) | C | Input | Power drawn by one unit when it is on |
| Contingency | D | Input | Uncertainty in that estimate. Smaller for measured hardware, larger for new designs |
| Sunlight duty | E | Input | Fraction of sunlit time that the unit is on |
| Eclipse duty | F | Input | Fraction of eclipse time that the unit is on |
| Sunlight avg (W) | G | Calculated | Equation 4.2 |
| Eclipse avg (W) | H | Calculated | Equation 4.3 |
| Equinox OAP (W) | I | Calculated | Equation 4.4 |
| Subsystem | J | Input | Label only |

**4.1 Duty cycle**

```
duty = time on in the period / length of the period
```

**4.2 Sunlight average**

```
P_sun,unit = Qty × P_each × (1 + contingency) × sunlight duty
```

**4.3 Eclipse average**

```
P_ecl,unit = Qty × P_each × (1 + contingency) × eclipse duty
```

**4.4 Equinox orbital average**

```
OAP_unit = (P_sun,unit × Td + P_ecl,unit × Te) / T
```

**Worked example: heaters** (1 × 300 W, 15% contingency, 50% sunlight duty, 100% eclipse duty)

```
P_sun = 1 × 300 × 1.15 × 0.50 = 172.5 W
P_ecl = 1 × 300 × 1.15 × 1.00 = 345.0 W
OAP   = (172.5 × 1364.1 + 345.0 × 72.0) / 1436.1 = 181.2 W
```

**Total row.** The sheet adds each column. With the sample data:

| Total | Value |
|---|---|
| Sunlight | 3,492.6 W |
| Eclipse | 3,586.3 W |
| Equinox OAP | 3,497.3 W |

These totals include unit contingency, but **not** the system margin, which is added in the Power balance tab.

---

## 5. Power balance tab

There is one column per season. Autumn equinox has the longest eclipse. Summer solstice has no eclipse, but has low flux and a large Sun angle. Winter solstice has the same Sun angle with higher flux.

The worked numbers below use the **autumn equinox** column unless stated otherwise.

### 5.1 Season

**Solar beta angle, β (row 3, input).** The angle between the Sun direction and the orbit plane. For an equatorial GEO it equals the Sun's declination:

| Season | β |
|---|---|
| Equinoxes | 0° |
| Summer solstice | +23.44° |
| Winter solstice | -23.44° |

For another date, a good approximation, where N is the day of the year, is:

```
β = 23.44° × sin[360° × (284 + N) / 365]
```

**Sun distance, r (row 4, input).** Earth-Sun distance in AU. An approximation is:

```
r = 1 - 0.0167 × cos[360° × (N - 4) / 365]
```

### 5.2 Orbit and eclipse

**Orbit period, T (row 6)**

```
T = 2π × √(a³ / μ) / 60          [min]
  = 1436.1 min = 23.93 h
```

This is one sidereal day, which is why it is slightly shorter than 24 h.

**Earth angular radius, ρ (row 7).** Half the angle that Earth covers as seen from the satellite:

```
ρ = asin(Re / a) = asin(6378.137 / 42164.17) = 8.70°
```

**Shadow time (row 8)**

```
if |β| < ρ:   t_shadow = (T / π) × acos(cos ρ / cos β)
if |β| ≥ ρ:   t_shadow = 0
```

The `acos` result must be in radians. At equinox β = 0, so this reduces to:

```
t_shadow = T × ρ / 180° = 1436.1 × 8.70 / 180 = 69.4 min
```

Because eclipses need |β| < 8.70°, they occur only for about 3 weeks either side of each equinox.

**Design eclipse time, Te (row 9)**

```
Te = t_shadow + Δt      (0 when there is no shadow)
   = 69.4 + 2.6 = 72.0 min
```

**Sunlit time, Td (row 10)**

```
Td = T - Te = 1436.1 - 72.0 = 1364.1 min
```

### 5.3 Load

**Sunlight load, Pd (row 12)**

```
Pd = (Loads sunlight total) × (1 + m) = 3492.55 × 1.10 = 3,842 W
```

**Eclipse load, Pe (row 13)**

```
Pe = (Loads eclipse total) × (1 + m) = 3586.3 × 1.10 = 3,945 W
```

**Orbital average load (row 14)**

```
OAP_load = (Pd × Td + Pe × Te) / T
         = (3842 × 1364.1 + 3945 × 72.0) / 1436.1
         = 3,847 W
```

This is close to the sunlight load because eclipse is only 5% of the orbit.

### 5.4 Array power required

**Direct supply to loads (row 16).** Array power needed to run the sunlight loads, including losses:

```
P_direct = Pd / ηsun = 3842 / 0.93 = 4,131 W
```

**Recharge energy (row 17).** Array energy needed to replace what the eclipse used. It passes through three losses: charging, the battery itself and discharging.

```
E_ch = Pe × (Te / 60) / (ηchg × ηbat × ηdis)
     = 3945 × 1.200 / (0.95 × 0.95 × 0.95)
     = 5,522 Wh
```

**Recharge power (row 18)**

```
P_ch = E_ch / trech = 5522 / 12 = 460 W
```

**Array power required (row 19)**

```
P_req = P_direct + P_ch = 4131 + 460 = 4,591 W
```

**Orbital average required (row 20)**

```
OAP_req = [P_direct × (Td / 60) + E_ch] / (T / 60)
        = [4131 × 22.734 + 5522] / 23.934
        = 4,155 W
```

This is higher than the orbital average *load*, because it includes the losses between the array and the loads.

### 5.5 Array power available

**Solar flux (row 22)**

```
S = S0 / r² = 1361 / 1.0037² = 1,351.0 W/m²
```

**Array output at beginning of life (row 23)**

```
p_BOL = S × ηcell × Id × [1 + α × (Top - Tref)] × cos β × kt
      = 1351.0 × 0.30 × 0.85 × [1 - 0.002 × (60 - 28)] × cos 0° × 1
      = 1351.0 × 0.30 × 0.85 × 0.936
      = 322.5 W/m²
```

**Array output at end of life (row 24)**

```
p_EOL = p_BOL × (1 - d)^L = 322.5 × 0.99^15 = 277.3 W/m²
```

**Array power at end of life (row 25)**

```
P_EOL = p_EOL × A = 277.3 × 18 = 4,992 W
```

**Orbital average generated (row 26).** The array produces nothing in eclipse, so its power is spread over the whole orbit:

```
OAP_gen = P_EOL × Td / T = 4992 × 1364.1 / 1436.1 = 4,742 W
```

### 5.6 Margins

**Array power margin (rows 28 and 29)**

```
Margin (W) = P_EOL - P_req     = 4992 - 4591     = 401 W
Margin (%) = P_EOL / P_req - 1 = 4992 / 4591 - 1 = 8.7%
```

**Orbital average margin (row 30)**

```
Margin (%) = OAP_gen / OAP_req - 1 = 4742 / 4155 - 1 = 14.1%
```

The array power margin is the stricter of the two at equinox, because it requires the battery to be recharged within `trech` and not over the whole sunlit period.

**Minimum array area (row 31)**

```
A_min = P_req / p_EOL = 4591 / 277.3 = 16.6 m²
```

These margins are on top of the unit contingency and system margin already in the loads.

### 5.7 Battery

**Energy drawn from battery (row 33)**

```
E_bat = Pe × (Te / 60) / ηdis = 3945 × 1.200 / 0.95 = 4,984 Wh
```

**Minimum capacity at beginning of life (row 34)**

```
C_min = E_bat / (DoD × kfade) = 4984 / (0.75 × 0.85) = 7,818 Wh
```

**Depth of discharge at end of life (row 35)**

```
DoD_EOL = E_bat / (Cbat × kfade) = 4984 / (8500 × 0.85) = 69.0%
```

### 5.8 Result (row 36)

The sheet shows **Closes** when all three conditions are true:

```
Array power margin      ≥ 0
Orbital average margin  ≥ 0
DoD_EOL                 ≤ DoD limit
```

Every season must close. With the sample data:

| | Autumn equinox | Summer solstice | Winter solstice |
|---|---|---|---|
| Array power required | 4,591 W | 4,131 W | 4,131 W |
| Array power, end of life | 4,992 W | 4,467 W | 4,768 W |
| Array power margin | 8.7% | 8.1% | 15.4% |
| Depth of discharge | 69.0% | 0% | 0% |
| Result | Closes | Closes | Closes |

Summer solstice has the smallest margin here, even though it has no eclipse.

---

## 6. Payload-only OAP

Use this when the bus supplies the power and you have no bus data. These fields are not in the sheet.

### 6.1 Fields

| Field | Symbol | Unit | Where it comes from |
|---|---|---|---|
| Unit power | P_unit | W | Datasheet or test |
| Duty cycle | duty | - | Fraction of the *mode* that the unit is on |
| Contingency | c | - | Uncertainty in the power estimate |
| Payload power efficiency | η_payload | - | Your converters and harness, see 6.2 |
| Time in mode | t_mode | h | Operations plan |
| Eclipse duration | Te | h | Orbit: 0 to 1.2 h for GEO |
| Orbit period | T | h | 23.93 h for GEO |

### 6.2 Payload power efficiency, η_payload

The power reaching your units, divided by the power drawn at the bus interface. Multiply the stages you own:

```
η_payload = η_converter × η_second stage × η_harness
Example:    0.88 × 0.98 = 0.86   (no second stage)
```

| Contributor | Typical range (rule of thumb) |
|---|---|
| Isolated DC/DC converter | 0.80 to 0.93 |
| Second-stage regulator, if any | 0.85 to 0.95 |
| Harness, filter and switches | 0.97 to 0.99 |
| **Overall** | **about 0.75 to 0.92** |

- Use datasheet or test values when you have them.
- Use 1.0 if unit powers were measured at the bus input, because the losses are already included.
- Converters are less efficient at light load, so standby may need its own, lower value.
- Do not include bus regulation, battery or array losses. The bus provider accounts for those.

### 6.3 Power in each mode, P_mode

```
P_mode = Σ(P_unit × duty) × (1 + c) / η_payload
```

### 6.4 Time in each mode, t_mode

List every mode in one orbit. The times must add up to the orbit period:

```
Σ t_mode = T = 23.93 h
```

### 6.5 Payload orbital average power

```
OAP_payload = Σ(P_mode × t_mode) / T
```

### 6.6 Energy per orbit

```
E_orbit = OAP_payload × T
```

### 6.7 Eclipse power and energy

`P_eclipse` is `P_mode` for whatever the payload does in shadow:

| Payload in eclipse | P_eclipse |
|---|---|
| Keeps operating | Operating power + any extra heater power |
| Standby | Standby power + heaters |
| Off | Survival heaters only, or zero |

```
E_eclipse = P_eclipse × Te
```

If the payload changes mode during the eclipse, add up power × time for each part.

### 6.8 Peak power

```
P_peak = highest simultaneous load × (1 + c) / η_payload
```

Report its duration too. Inrush current at switch-on is a separate figure.

### 6.9 Worked example

Made-up numbers: c = 15%, η_payload = 0.90.

| Mode | Unit power | P_mode at the interface | t_mode | Energy |
|---|---|---|---|---|
| Operating | 400 W | 400 × 1.15 / 0.90 = 511.1 W | 16.00 h | 8,178 Wh |
| Standby | 120 W | 120 × 1.15 / 0.90 = 153.3 W | 6.73 h | 1,033 Wh |
| Eclipse | 150 W | 150 × 1.15 / 0.90 = 191.7 W | 1.20 h | 230 Wh |
| **Total** | | | **23.93 h** | **about 9,440 Wh** |

```
OAP_payload = 9440 / 23.93 = 394 W
P_peak      = 511 W
E_eclipse   = 230 Wh
```

### 6.10 Check against the bus allocation

```
OAP margin     = allocated OAP / OAP_payload - 1            ≥ 0
Peak margin    = allocated peak / P_peak - 1                ≥ 0
Eclipse margin = allocated eclipse power / P_eclipse - 1    ≥ 0
```

If there is no allocation yet, state your OAP, peak and eclipse power as requirements on the bus.

**Give the bus provider:** OAP, peak and its duration, power in each mode, eclipse and survival power, inrush current, and the contingency you included.

**Ask the bus provider for:** allocated OAP and peak at end of life, power allowed in eclipse and safe mode, bus voltage range, current limit per feed, the interface point, and any limits on when you can operate.

---

## 7. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Mixing minutes and hours | Energy wrong by 60 times | Divide minutes by 60 before calculating Wh |
| Checking equinox only | Misses the solstice case | Check every season |
| Using beginning-of-life array power | Margin looks too large | Use end-of-life power |
| Treating OAP as peak power | Overload when a large unit switches on | Check peak power separately |
| Counting losses or contingency twice | Oversized design | Agree the interface point and who holds each margin |
| Averaging over a year | Hides the worst day | Use the worst-case orbit |
| Counting cold spares | Load too high | Enter powered units only |

**Peak example.** The sample thruster draws 1,500 W but averages only 79 W in sunlight at 5% duty. The OAP result alone does not show whether the array and battery can support it while it is firing.

---

## 8. Assumptions and limits

- The orbit is circular and equatorial. For an inclined orbit, β is not equal to the Sun's declination and must be calculated separately.
- Earth's shadow is modelled as a cylinder, with a fixed allowance for penumbra.
- Eclipses by the Moon are not included. They can happen outside the equinox seasons and need a separate analysis.
- The same loads are used in every season. If heater use changes, make a separate load case.
- Recharge power is constant. Real lithium-ion charging tapers near full charge.
- Degradation is the same each year. Real radiation damage varies with solar activity.
- The sheet does not check peak load, charge current limits, or that `trech` is shorter than the sunlit time.
- Sample values and rule-of-thumb ranges are for early estimates only. Replace them with datasheet, analysis or test data before making design decisions.

---

## 9. Equation summary

| Quantity | Equation |
|---|---|
| Orbit period | `T = 2π √(a³/μ)` |
| Earth angular radius | `ρ = asin(Re/a)` |
| Eclipse time | `Te = (T/π) acos(cos ρ / cos β) + Δt`, zero if \|β\| ≥ ρ |
| Sunlit time | `Td = T - Te` |
| Unit average power | `Qty × P_each × (1 + contingency) × duty` |
| Sunlight or eclipse load | `Pd` or `Pe` = `Σ(unit averages) × (1 + m)` |
| Orbital average load | `OAP_load = (Pd Td + Pe Te) / T` |
| Recharge energy | `E_ch = Pe Te / (ηchg ηbat ηdis)` |
| Array power required | `P_req = Pd/ηsun + E_ch/trech` |
| Orbital average required | `OAP_req = (Pd Td/ηsun + E_ch) / T` |
| Solar flux | `S = S0 / r²` |
| Array output, BOL | `p_BOL = S ηcell Id [1 + α(Top - Tref)] cos β kt` |
| Array power, EOL | `P_EOL = p_BOL (1 - d)^L A` |
| Orbital average generated | `OAP_gen = P_EOL Td / T` |
| Array power margin | `P_EOL / P_req - 1` |
| Orbital average margin | `OAP_gen / OAP_req - 1` |
| Minimum array area | `A_min = P_req / p_EOL` |
| Battery energy drawn | `E_bat = Pe Te / ηdis` |
| Minimum battery capacity | `C_min = E_bat / (DoD × kfade)` |
| Depth of discharge, EOL | `DoD_EOL = E_bat / (Cbat × kfade)` |
| Payload mode power | `P_mode = Σ(P_unit × duty) (1 + c) / η_payload` |
| Payload OAP | `OAP_payload = Σ(P_mode × t_mode) / T` |
| Payload eclipse energy | `E_eclipse = P_eclipse × Te` |
