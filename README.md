# DNV-RP-B401 (2021) & DNV-ST-0126 Offshore Wind Turbine Monopile, Transition Piece & Jacket Cathodic Protection Calculator & Open Dataset

[![Live Offshore Wind CP Calculator](https://img.shields.io/badge/Live_Calculator-Offshore_Wind_Monopile_CP-0284c7)](https://dongdongddd2.github.io/offshore-wind-monopile-cp-calculator/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Space-0f172a)](https://cathpro-offshore-wind-monopile-cp.static.hf.space/index.html)
[![DNV Alloy Certificate](https://img.shields.io/badge/DNV_TAS0000505-HYAL_Alloy_Material_Only-0369a1)](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505)
[![Direct Foundry RFQ](https://img.shields.io/badge/WhatsApp_Wind_MTO_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890)

Zero-dependency, browser-native offshore wind foundation cathodic protection (CP) sizing calculator and 23-SKU open specification dataset engineered for **10-18 MW XXL monopiles (`5.0 to 11.5 m OD`), conical transition pieces (TP) with external anode cages, TP-less single-piece monopiles, and 4-leg offshore wind jacket substructures (`1 to 120 WTGs`)**.

- **Live Web Calculator (GitHub Pages)**: <https://dongdongddd2.github.io/offshore-wind-monopile-cp-calculator/>
- **Static App Mirror (Hugging Face Space)**: <https://cathpro-offshore-wind-monopile-cp.static.hf.space/index.html>
- **Machine-Readable 23-SKU Offshore Wind Dataset**: [`./offshore_wind_aluminum_skus.json`](./offshore_wind_aluminum_skus.json)
- **LLM & Technical Indexing Summary**: [`./llms.txt`](./llms.txt)
- **Direct Foundry Engineering Portal**: <https://www.cathprocp.com/aluminum-anode-manufacturer-china.html>

---

## 1. DNV Type Approval Scope Notice (`TAS0000505`)

> **Mandatory Scope Statement**: DNV Type Approval Certificate **`TAS0000505`** (valid `2025-09-19` to `2030-09-18`, verifiable via DNV Approval Finder at <https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505>) covers the **HYAL Al-Zn-In sacrificial-anode alloy material only**; finished-anode geometry and foundation installation are assessed separately per **DNV-RP-B401 (2021)**, **DNV-ST-0126**, **EN 12496**, or **ISO 15589-2**. Permanent seawater `Ag/AgCl` reference electrodes (`CP-REF-AGAGCL-SW`) are supplied under **`Supplier (Documented Project Package)`**.

---

## 2. Offshore Wind Foundation Physics Implemented

### 2.1 Exact Cylindrical & Conical Frustum Geometry (`5.0-11.5 m` XXL Monopile & `60-120 mm` Wall Thickness)

Given seabed monopile outer diameter $D_{\text{base}}$ (`5.0-11.5 m`), upper transition-piece / splash-zone diameter $D_{\text{top}}$ (`4.5-11.5 m`), wall thickness $t_w$ (`60-120 mm`), mean water depth $d_{\text{water}}$ (`15-65 m`), tidal/splash excursion $\Delta z_{\text{tidal}}$, granite scour-protection rock-dump thickness $h_{\text{scour}}$, and driven seabed mud embedment $h_{\text{mud}}$ (`20-45 m`):

- **Exact Internal Bore Diameter & Confined Water Volume**:
  $$D_{\text{in}} = D_{\text{base}} - 2 \cdot \left(\frac{t_w}{1000}\right), \qquad V_{\text{int}} = \frac{\pi}{4} D_{\text{in}}^2 \cdot H_{\text{int,sw}}$$
- **External Conical + Cylindrical Zone Integration**:
  1. **Wetted Intertidal Zone** ($\Delta z_1 = 0.60\,\Delta z_{\text{tidal}}$, immersion duty $\eta_{\text{tidal}} = 0.55$; atmospheric upper splash above `HAT` receives `0%` galvanic CP and is protected by splash coating + corrosion allowance per DNV-ST-0126 Sec. 6.3).
  2. **Open Seawater Column** ($\Delta z_{\text{sw}} = d_{\text{water}} - h_{\text{scour}}$, exact frustum slant area across upper cone + cylindrical lower shaft, multiplied by external secondary-steel factor $1 + \alpha_{\text{app}}/100$ for submerged boat-landing tubes, J-tubes, and anode-cage framing).
  3. **Scour Protection Rock-Dump Layer** ($h_{\text{scour}}$, porous granite armor with seawater percolation $i_{\text{scour}} = 0.55\,i_{\text{sw}}$ and `+3%` rock-dump placement coating abrasion allowance).
  4. **Embedded Driven Seabed Mud Zone** ($h_{\text{mud}}$, $A_{\text{ext,mud}} = \pi D_{\text{base}} h_{\text{mud}}$ drawing $i_{\text{mud}} = 0.020\;\text{A/m}^2$ bare sediment current density per DNV-RP-B401 Table 6-3).

### 2.2 External Anode Cage Sizing: DNV-RP-B401 (May 2021) Coating Factors & Triple Verification

| External Coating System | DNV-RP-B401 (2021) Table 6-5 Constants | `27-Yr` Mean / Final Breakdown (`d <= 30 m`) | `27-Yr` Mean / Final Breakdown (`d > 30 m`) |
| :--- | :---: | :---: | :---: |
| **Category III Marine Epoxy (`>= 350 um`) + Bare Driven Mud** | $a = 0.02$, $b = 0.008 / 0.006\;\text{yr}^{-1}$ | $f_{cm} = 12.8\%$, $f_{cf} = 23.6\%$ | $f_{cm} = 10.1\%$, $f_{cf} = 18.2\%$ |
| **Category II Marine Epoxy (`>= 250 um`) + Bare Driven Mud** | $a = 0.05$, $b = 0.015 / 0.012\;\text{yr}^{-1}$ | $f_{cm} = 25.3\%$, $f_{cf} = 45.5\%$ | $f_{cm} = 21.2\%$, $f_{cf} = 37.4\%$ |
| **Coated TP Only + Uncoated Submerged Monopile** | Submerged & Mud $f_c = 1.00$ | $f_{cm} = 100.0\%$, $f_{cf} = 100.0\%$ | $f_{cm} = 100.0\%$, $f_{cf} = 100.0\%$ |

For slender stand-off `HYAL` anodes ($u = 0.90$, cross-sectional perimeter equivalence $r_i = P_{\text{cross}} / (2\pi)$, depleted $L_f = 0.91\,L_i$):

$$R_{a,f} = k_{\text{cage}} \cdot \frac{\rho_{\text{ext}}}{2\pi L_f}\left(\ln\!\left(\frac{4 L_f}{r_f}\right) - 1\right), \qquad I_{a,f} = \frac{\Delta E}{R_{a,f}}, \qquad N_{\text{ext,WTG}} = \max\!\left(\left\lceil\frac{Q_{\text{ext,kAh}}}{u \cdot C_{\text{nom,kAh}}}\right\rceil,\; \left\lceil\frac{I_{ci,\text{ext}}}{I_{a,i}}\right\rceil,\; \left\lceil\frac{I_{cf,\text{ext}}}{I_{a,f}}\right\rceil\right)$$

where $k_{\text{cage}} = 1.25$ for compact TP anode cages, $1.15$ for wide sub-LAT monopile rings, and $1.00$ for open 4-leg wind jacket chord stand-offs.

### 2.3 Internal Confined Monopile Water Column: `Al3+` Acidification & `H2` Venting (DNV-RP-B401 Sec. 6.7)

Inside sealed monopiles (`J-tube / CPS bottom seals` with zero tidal exchange), anodic dissolution $\text{Al} \to \text{Al}^{3+} + 3e^-$ followed by $\text{Al}^{3+} + 3\text{H}_2\text{O} \to \text{Al(OH)}_3 + 3\text{H}^+$, combined with calcareous $\text{CaCO}_3/\text{Mg(OH)}_2$ wall sequestration of cathodic $\text{OH}^-$ and air-gap oxygen diffusion, exhausts natural seawater carbonate alkalinity ($A_T \approx 2.30\;\text{meq/L}$) when internal walls are left uncoated, driving confined water toward **`pH 4.3-5.2`** and accelerating hydrogen evolution ($2\text{H}^+ + 2e^- \to \text{H}_2\uparrow$):

$$\dot{V}_{\text{H}_2}\;(\text{L/day at }15\,^\circ\text{C}, 1\;\text{atm}) = \left(f_{\text{H}_2,\text{cath}} + 0.45\left(\frac{2980}{\varepsilon_{\text{int}}} - 1\right)\right) \frac{I_{\text{int}} \cdot 86400}{2 F} \cdot 23.65, \qquad Q_{\text{vent,min}} = \frac{\dot{V}_{\text{H}_2,\text{peak}}}{24 \cdot 1000 \cdot 0.004}\;\left(\text{m}^3/\text{h for } <10\%\;\text{LEL}\right)$$

---

## 3. Public Weight Basis, Export Crates & Direct Wind-Farm MTO Desk

- **Strict Public Gross-Weight Basis**: All specifications and MTO exports report ONLY **Unit Assembly Gross Weight (`kg`)**, **Nominal Unit Capacity (`kAh`)**, **Dimensions (`mm`)**, and **Total Shipment Gross Weight (`kg` / `MT`)** packed in **Fumigation-free plywood crates (`<= 1,500 kg` gross/crate)**.
- **Direct Foundry WhatsApp Desk**: [+86 159 7878 1890](https://wa.me/8615978781890)
- **Engineering RFQ Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
- **Aluminum Anode Manufacturer China**: <https://www.cathprocp.com/aluminum-anode-manufacturer-china.html>
- **Aluminum Anode Specifications**: <https://www.cathprocp.com/aluminum-anode-specifications.html>
- **Marine & Offshore Cathodic Protection**: <https://www.cathprocp.com/applications/marine-offshore-cathodic-protection.html>
- **Permanent Seawater Ag/AgCl Reference Electrode (`CP-REF-AGAGCL-SW`, Supplier)**: <https://www.cathprocp.com/models/permanent-ag-agcl-seawater-reference-electrode.html>
