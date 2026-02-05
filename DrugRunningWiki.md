# Work Stations & Tools

The mod utilizes various **Workstations**. Both **Crafting Stations** and similar **Tools** (for example **Drying Rack**, **Storage Pallet**) support different crafting and production processes, depending on product type and quantity.

Some stations act as an alternative to hand-crafting by providing higher yields, while others are **required** to manufacture specific products.

---

## Kits

All stations and tools are available in **Kit** form for placement.

- Most stations can be **dismantled** back into their kit versions using a **Screwdriver** (vanilla).
- **Static** versions **cannot** be dismantled or moved.
- **Pill Press (non-static)** cannot be dismantled, but **can** be picked up and placed on most solid surfaces.

---

## Crafting Stations

### Lab Station

The **Lab Station** is primarily used for **Methamphetamine** production. The ingredients attached determine the batch type that can be crafted.

- Each batch has a **risk chance** of a chemical explosion.
- Risk increases with every batch crafted.
- Can explode on the **first** craft.
- Explosions are currently **theatrical**:
  - Minimal damage
  - Batch is still produced
  - Player is knocked unconscious for approximately **30 seconds**

---

### Production Table

Used for compressing and packaging refined products into bricks.

---

### Pill Press

Used for pill-based drug manufacturing.

- [Ecstasy Manufacturing](Ecstasy-Manufacturing)

---

### Chemical Barrel

**Chemical Barrels** are available in four colour variants:
- Blue
- Green
- White
- Hazmat Yellow

The primary function of the **Chemical Barrel** is **Cocaine Manufacturing**.

#### Cocaine Manufacturing Requirements

To manufacture cocaine in bulk, the following must be attached to the barrel:

- 8 × **Coca Leaves**  
  - Must be **all dried** or **all fresh**
- 1 × **Sulfuric Acid**
- 1 × **Gasoline Canister** (vanilla Jerry Can filled with gasoline)
- **Baking Soda** (required tool, held in hands)

Once all ingredients are attached and the tool is in-hand, the crafting prompt will appear.

- **Dried leaves** provide a **higher yield** than fresh leaves
- Fresh leaves offer a faster but lower-profit option

#### Opium-Based Products (Update 1.05+)

The Chemical Barrel also supports **Opium** production.

**Recipes:**
- 3 × stacks of 10 Opium + Acetic Anhydride + Gasoline (Jerry Can as tool)  
  → **Black Tar Heroin Knots**
- 3 × stacks of 10 Opium + Acetic Anhydride + Baking Soda + Jerry Can as tool  
  → **Brown Heroin Piles**

---

### Production Table Recipes

- 2 × stacks of 10 **Brown Heroin Piles** + Duct Tape  
  → **1 Brick of Brown**
- 5 × stacks of 10 **Black Tar** + Duct Tape  
  → **1 Brick of Black Tar**
- 2 × stacks of 10 **Fentanyl Piles** + Duct Tape  
  → **1 Brick of Fentanyl**

---

## Other Tools

### Grow Tent

The **Grow Tent** provides a **single-slot** portable cultivation option.

- Can be dismantled into a kit using a **Screwdriver**
- Designed for mobile growing operations

> Future updates may expand yield output.

---

### Grow Pot

The **Grow Pot** also provides a **single-slot** portable cultivation option.

- Can be dismantled into a kit using a **Screwdriver**
- Designed for flexibility and relocation

---

### Drying Rack

The **Drying Rack** increases production output for **Cannabis** and **Coca Leaves**.

**Slots:**
- 24 × Cannabis **Bud Branch** slots
- 8 × **Coca Leaf** attachment slots

**Drying Process:**
- Default drying duration: **10 minutes**
- Timer begins when items are attached
- Once complete, dried items drop to the ground beneath the rack

Notes:
- Persistence is controlled by `Lifetime` values in `types.xml`
- Players are encouraged to remain nearby to collect output

---

### Storage Pallet

The **Storage Pallet** allows visual stacking and display of manufactured bricks.

- Large number of attachment slots
- Bricks visually stack as they are attached
- **No cargo storage capacity**

Used purely for **storage visibility and organisation**.
