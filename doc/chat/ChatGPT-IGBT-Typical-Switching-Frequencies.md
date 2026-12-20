# IGBT Typical Switching Frequencies

**User:** Anonymous  
**Created:** 2026/6/28 15:05:28  
**Updated:** 2026/6/28 15:11:44  
**Exported:** 2026/6/28 15:12:32  
**Link:** [<https://chatgpt.com/c/6a411c01-d63c-83ed-8940-c4ed7d08396b>](https://chatgpt.com/c/6a411c01-d63c-83ed-8940-c4ed7d08396b)

## Prompt:

6/28/2026, 3:05:28 PM

what are typical work-frequencies / eigen-frequencies of Insulated-gate bipolar transistors (IGBTs)?

## Response:

6/28/2026, 3:05:28 PM

The answer depends on what you mean by "eigen-frequency." For an IGBT, there isn't a single natural resonant frequency in the same sense as a mechanical structure. People usually mean one of three things:

1.  **Typical switching (operating) frequency** (most common)
2.  **Maximum practical switching frequency**
3.  **Intrinsic electrical time constants / transit frequencies**

Here's a breakdown.

| Application                           | Typical switching frequency |
|---------------------------------------|----------------------------:|
| Motor drives                          |                    2-20 kHz |
| Industrial inverters                  |                    2-15 kHz |
| Solar/string inverters                |                    5-30 kHz |
| UPS systems                           |                    5-20 kHz |
| Induction heating (specialized IGBTs) |                  20-100 kHz |
| Traction (railway)                    |                500 Hz-5 kHz |

### Why IGBTs don't switch much faster

Unlike MOSFETs, IGBTs are minority-carrier devices. When turning off, stored charge inside the device produces the well-known **current tail**, which limits switching speed and increases losses.

Typical switching times are roughly:

- Turn-on: **100-500 ns**
- Turn-off: **300 ns-5 µs**
- Current tail: **hundreds of ns to several µs**

Because switching loss scales approximately with switching frequency,

``` math
P_{\text{switch}} \approx E_{\text{switch}}\,f_s,
```

the device quickly overheats if pushed to very high frequencies.

------------------------------------------------------------------------

### Maximum practical frequencies

Depending on technology:

- Older IGBTs: **5-20 kHz**
- Modern field-stop / trench IGBTs: **20-50 kHz**
- Specialized small devices: **50-100 kHz** (occasionally a bit higher)

Above roughly **100 kHz**, designers almost always switch to wide-bandgap devices such as Silicon Carbide MOSFET or Gallium Nitride transistor because they have much lower switching losses.

------------------------------------------------------------------------

### Intrinsic "eigen-frequencies"

If you're asking about the semiconductor's internal speed, it's much faster than its usable switching frequency.

The intrinsic electrical response corresponds to time constants on the order of

- **10-100 ns** for some internal processes,
- implying characteristic frequencies of roughly **10-100 MHz**.

However, these are **not usable operating frequencies**. The limiting factor is stored charge and switching energy, not the device's small-signal bandwidth.

------------------------------------------------------------------------

### Package and parasitic resonances

Real IGBT modules also have parasitic inductance and capacitance that create ringing.

Typical resonant frequencies are:

- **5-50 MHz** for large power modules,
- **20-200 MHz** for discrete TO-247 devices with short connections.

These resonances appear as voltage and current ringing during switching and are generally something designers try to damp rather than exploit.

------------------------------------------------------------------------

### Rule of thumb

- **Operate:** **2-20 kHz** (most common)
- **High-performance IGBT:** **20-50 kHz**
- **Upper practical limit:** around **100 kHz**
- **Parasitic resonances:** **10-100 MHz**
- **Intrinsic semiconductor time constants:** correspond to approximately **10-100 MHz**, but these do not determine the practical switching frequency.

If you're asking in the context of **power electronics**, the first numbers (kHz range) are usually the relevant ones. If you're asking from a **device physics** or **small-signal modeling** perspective, then the MHz-range intrinsic or parasitic frequencies are the more appropriate interpretation.

## Prompt:

6/28/2026, 3:08:32 PM

ok, so what are typical switching frequencies of IGBTs in power supply units or solar power inverters? i assume the ranges are more narrow than 5–30 kHz

## Response:

6/28/2026, 3:08:33 PM

Yes. In commercial designs the actual switching frequencies are usually clustered much more tightly than the broad "5–30 kHz" range suggests. The exact value is chosen as a compromise between efficiency, magnetic component size, EMI, and audible noise.

Here's what you'll typically encounter:

| Application | Common switching frequency |
|----|---:|
| Residential solar string inverter (IGBT) | **8–16 kHz** (10 kHz and 16 kHz are especially common) |
| Three-phase commercial PV inverter | **4–12 kHz** |
| Central utility-scale PV inverter | **2–8 kHz** |
| Industrial UPS | **8–16 kHz** |
| High-power AC motor drives | **2–8 kHz** |
| Low-power motor drives | **8–16 kHz** |
| Welding power supplies | **15–40 kHz** |
| Induction heating | **20–80 kHz** |

### Why these values?

The switching loss is approximately

``` math
P_{\text{sw}} = (E_{\text{on}}+E_{\text{off}})\,f_{\text{sw}},
```

so doubling the switching frequency nearly doubles the switching losses.

At the same time:

- Higher frequency → smaller inductors and transformers
- Higher frequency → lower current ripple
- Higher frequency → more EMI
- Higher frequency → significantly higher semiconductor losses

The optimum for silicon IGBTs often ends up around **10–15 kHz**.

### Solar inverters

For a **5–20 kW residential string inverter**, a very common choice is:

- **10 kHz**
- **16 kHz**

16 kHz is attractive because it's at or just above the upper limit of human hearing, reducing audible acoustic noise from magnetic components.

Larger commercial and utility-scale systems often use lower frequencies:

- **2.5 kHz**
- **4 kHz**
- **8 kHz**

because switching losses dominate at high power.

### Power supplies

Here it's important to distinguish the topology.

If you mean an **offline SMPS** (computer PSU, server PSU, telecom PSU), modern designs **rarely use IGBTs as the main switching devices**. They almost always use MOSFETs (and increasingly SiC or GaN devices) because they switch efficiently at much higher frequencies:

- MOSFET: **50–500 kHz** is common
- GaN: **100 kHz–1 MHz** or more

IGBTs are generally reserved for **higher-power converters** (roughly above 5–10 kW) where conduction losses become more important than switching speed. In those cases, you'll often see switching frequencies in the **5–20 kHz** range.

### A practical rule of thumb

If you encounter an IGBT in a modern power converter:

- **\< 10 kW:** around **10–20 kHz** (if IGBTs are used at all)
- **10–100 kW:** around **4–10 kHz**
- **100 kW–1 MW:** around **2–6 kHz**
- **\> 1 MW:** often **1–3 kHz**

These are not strict limits, but they reflect common engineering trade-offs and are representative of many commercial industrial drives, UPS systems, and solar inverters.

------------------------------------------------------------------------

Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)
