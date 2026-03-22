# 💉 CZ Stims — Server Wiki

Custom injectable stims added by the **CZ Stims** mod by **Cookup**. Nine fully scripted stimulant injectors with unique combat and survival effects, a tiered crafting system using vanilla meds, and a custom injector case. Built for PvP, PvE, and hardcore survival.

All stims use **custom models** — no reused vanilla assets. Single-use: once injected, the item is consumed.

---

## Mod Info

| | |
|---|---|
| **Author** | Cookup |
| **Mod Type** | Character, Economy, Environment, Equipment, Props |
| **File Size** | 18.5 MB |
| **Workshop** | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=CZstims) |
| **Discord** | [discord.gg/MGyuavavGN](https://discord.gg/MGyuavavGN) |

---

## Stim Overview — By Tier

Stims are organized into three tiers reflecting their power and crafting complexity. Higher tiers require rarer ingredients or multi-step crafting.

### T1 — Basic Compounds

| Color | Name | Effect |
|-------|------|--------|
| 🔵 Blue | **Glassgrip Injector** | Max stamina, -20 shock. Steady aim for sharpshooters. |
| 🟤 Brown | **Coagulin Shot** | Removes all bleeding sources instantly. Doesn't heal — just buys time. |
| 🟢 Green | **Immunex Serum** | Clears all active modifiers (sickness, infection, etc.), +15 HP, max stamina, activates painkillers. |
| 🟠 Orange | **Frenzy Dose** | +60 shock, activates epinephrine. Combat adrenaline spike for aggressive pushes. |
| 🩷 Pink | **Stabilin Pop** | Activates epinephrine + painkillers, -30 shock. Reduces weapon sway and improves recoil control. |

### T2 — Advanced Stims

| Color | Name | Effect |
|-------|------|--------|
| 🟣 Purple | **Overdrive Cartridge** | +50 shock, activates epinephrine, but **costs 10 HP**. High risk, high reward. |
| 🔴 Red | **Redline Injector** | Full health restore (100 HP), activates painkillers. The go-to combat medic stim. |
| 🟡 Yellow | **Crutchstick Booster** | Max water & energy, -25 shock, +1.5 heat comfort. Keeps you moving in the cold. |

### T3 — Ultra Stim

| Color | Name | Effect |
|-------|------|--------|
| ⚫ Black | **Blackout Synth** | Full health restore, +25 shock, max stamina/water/energy, activates painkillers. The ultimate emergency override. |

> **Shock Note:** +shock values mean the stim *adds* shock resistance, making you harder to knock unconscious. Too much at once can still knock you out — use wisely.

---

## 🧳 CZ Injector Case

A 2×2 compact field injector case with modular, pressure-sealed slots. Holds up to **16 medical items**:

| Slot Type | Count | Accepts |
|-----------|-------|---------|
| Injector | 9 | Any CZ Stim (Black, Blue, Brown, Green, Orange, Pink, Purple, Red, Yellow) |
| Epipen | 3 | Epinephrine Auto-Injector |
| Morphine | 2 | Morphine Auto-Injector |
| PO-X | 2 | PO-X Antidote (AntiChemInjector) |

**Crafting:** Black Boonie Hat + Metal Wire → CZ Injector Case

---

## ⚗️ Crafting Recipes

All stim recipes are **hands-only instant craft** (1.5s animation) — no crafting station required. Combine two vanilla medical items to produce a colored stim.

### T1 Recipes — Basic Compounds

| Result | Ingredient 1 | Ingredient 2 |
|--------|-------------|-------------|
| 🔵 **Blue** — Glassgrip Injector | Epinephrine | Epinephrine |
| 🟤 **Brown** — Coagulin Shot | Morphine | Morphine |
| 🟢 **Green** — Immunex Serum | PO-X Antidote | PO-X Antidote |
| 🟠 **Orange** — Frenzy Dose | Morphine | Epinephrine |
| 🩷 **Pink** — Stabilin Pop | Epinephrine | Morphine |

### T2 Recipes — Advanced Stims

| Result | Ingredient 1 | Ingredient 2 |
|--------|-------------|-------------|
| 🔴 **Red** — Redline Injector | Morphine | PO-X Antidote |
| 🟣 **Purple** — Overdrive Cartridge | Epinephrine | PO-X Antidote |
| 🟡 **Yellow** — Crutchstick Booster | PO-X Antidote | Epinephrine |

### T3 Recipe — Ultra Stim

| Result | Ingredient 1 | Ingredient 2 |
|--------|-------------|-------------|
| ⚫ **Black** — Blackout Synth | CZ_Stim_Pink | PO-X Antidote |

> **Note:** The Black stim requires a **crafted Pink stim** as an ingredient, making it a two-step craft — the rarest and most powerful stim in the system.

### Utility Recipe

| Result | Ingredient 1 | Ingredient 2 |
|--------|-------------|-------------|
| 🧳 **Injector Case** | BoonieHat_Black | MetalWire |

### Crafting Ingredient Matrix

```
                 Epinephrine    Morphine    PO-X Antidote
Epinephrine         Blue        Orange         Purple
Morphine            Pink         Brown          Red
PO-X Antidote      Yellow        —             Green
```

**T3 special:** Pink Stim + PO-X Antidote → Black

---

## Zombie Spawn Info

CZ Stims spawn on **medical zombie types** as cargo loot through the `medicalsStims` random preset.

### Spawn Preset

**Preset name:** `medicalsStims`  
**Spawn chance:** 66% that a qualifying zombie carries this loot pool  
**Per-item chance:** 5% for each stim (equal weight across all 9 colors + case)

| Item | Chance |
|------|--------|
| CZ_Stim_Black | 5% |
| CZ_Stim_Blue | 5% |
| CZ_Stim_Brown | 5% |
| CZ_Stim_Green | 5% |
| CZ_Stim_Orange | 5% |
| CZ_Stim_Pink | 5% |
| CZ_Stim_Purple | 5% |
| CZ_Stim_Red | 5% |
| CZ_Stim_Yellow | 5% |
| CZ_Stim_Case | 5% |

### Zombie Types That Carry Stims

These medical zombies can spawn with CZ Stims in their cargo:

| Zombie Classname | Description | Also Carries |
|-----------------|-------------|--------------|
| ZmbF_DoctorSkinny | Female Doctor | toolsMedic, hatsMedic |
| ZmbF_NurseFat | Female Nurse | toolsMedic |
| ZmbF_ParamedicNormal_Blue | Female Paramedic (Blue) | toolsMedic, medicalsAdvanced |
| ZmbF_ParamedicNormal_Green | Female Paramedic (Green) | toolsMedic, medicalsAdvanced |
| ZmbF_ParamedicNormal_Red | Female Paramedic (Red) | toolsMedic |
| ZmbF_PatientOld | Female Patient | toolsMedic |
| ZmbM_DoctorFat | Male Doctor | toolsMedic, hatsMedic |
| ZmbM_ParamedicNormal_Black | Male Paramedic (Black) | toolsMedic |
| ZmbM_ParamedicNormal_Blue | Male Paramedic (Blue) | toolsMedic |
| ZmbM_ParamedicNormal_Green | Male Paramedic (Green) | toolsMedic |
| ZmbM_ParamedicNormal_Red | Male Paramedic (Red) | toolsMedic |
| ZmbM_PatientSkinny | Male Patient | toolsMedic |

> **Tip:** Look for medical zombies around hospitals, clinics, and medical buildings. Paramedics in Blue and Green have the best loot tables — they carry both advanced medical supplies AND stims.

---

## Quick Reference — Classnames

For server admins and traders:

```
CZ_Stim_Black
CZ_Stim_Blue
CZ_Stim_Brown
CZ_Stim_Green
CZ_Stim_Orange
CZ_Stim_Pink
CZ_Stim_Purple
CZ_Stim_Red
CZ_Stim_Yellow
CZ_Stim_Case
```

### Item Specs

| Property | Stims | Case |
|----------|-------|------|
| Size | 1×2 | 2×2 |
| Weight | 60g | 150g |
| Base Class | Epinephrine | Inventory_Base |
| Sound Impact | Plastic | Plastic |

---

## Stim Tier Guide

### T1 — Basic Compounds (Easy to Craft)
- 🔵 **Blue** — Max stamina + reduced shock. Run and gun.
- 🟤 **Brown** — Stops all bleeding instantly. Emergency bandage replacement.
- 🟢 **Green** — Clears all diseases/infections. The cure-all.
- 🟠 **Orange** — Big shock boost + epinephrine. Push aggressively.
- 🩷 **Pink** — Epinephrine + painkillers + shock reduction. Steady aim.

### T2 — Advanced Stims (Requires PO-X Antidote)
- 🟣 **Purple** — Shock + epinephrine, but costs 10 HP. Risky.
- 🔴 **Red** — Full HP, painkillers. Best pure heal.
- 🟡 **Yellow** — Max food/water + warmth. Long-haul survival.

### T3 — Ultra Stim (Two-Step Craft)
- ⚫ **Black** — Full HP + shock + stamina + water + energy + painkillers. Best overall, hardest to craft (requires Pink stim → then combine with PO-X).

---

## FAQ

**Q: What does "+shock" mean? Will it knock me out?**  
A: Shock in DayZ determines consciousness. Adding shock resistance makes you harder to knock out from hits. However, stacking too much stimulant shock at once can have the opposite effect — moderation matters.

**Q: Is CZ Stims compatible with InediaPain?**  
A: Not officially tested. If you run into issues, report them on the [Discord](https://discord.gg/MGyuavavGN).

**Q: Can I find stims without crafting?**  
A: Yes — all 9 stims and the injector case can drop from medical zombies (doctors, nurses, paramedics, patients). See the Zombie Spawn Info section above.

---

## Other Mods by Cookup

- Can Collection
- Expanded Suppressors
- Banned Shirts
- Medical Stims
- Suicide Timer
- Paintball Guns
- Gas Mask Filter Suppressor

---

> *CZ Stims by Cookup — please do not repack or redistribute. You're welcome to learn from it — just credit where it's due.*
