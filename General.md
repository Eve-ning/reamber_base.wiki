# Naming Conventions

### 📄 **cOM_XXXXX:**
Class of osu!mania object XXXXX

### 📄 **HO:** Hit Object(s)

`192,192,2909,1,0,0:0:0:0:`

### 📄 **EHO:** Editor Hit Object(s)

`00:00:015 (15|0,15|2,242|3,324|0,324|1) - `

### 📄 **TP:** Timing Point(s)

`207400,-82.6789,4,3,0,20,0,0`

### 📄 **BreakP:** Break Period(s)

`2,170332,174891`

---

### 💡  **Value:**

Value usually represents the actual value of the parameter.
This applies to columns of HitObjects and real values of TimingPoints.

⚪️ _We would address column numbers as **1, 2, 3, 4,** while .osu stores it as **64, 192, 320, 448**._

⚪️ _We would address TimingPoint values as **1.0x, 0.5x,** while .osu stores it as **-100, -200**._

### 💡  **Code:**

Code usually represents the .osu value of the parameter.
This applies to code of HitObjects (1st Parameter) and TimingPoints (2nd Parameter).

⚪️ _osu! will address column numbers as **64, 192, 320, 448,** while we see it as **1, 2, 3, 4**._

⚪️ _osu! will address TimingPoint values as **-100, -200,** while we see it as **1.0x, 0.5x**._