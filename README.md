<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=7c5cbf&height=200&section=header&text=MATHLE&fontSize=90&fontColor=0f0e11&fontAlignY=38&desc=Matematický%20Wordle&descAlignY=58&descColor=0f0e11" />

[![Live Demo](https://img.shields.io/badge/🌐%20Hrať%20online-saloncuk.sk/mathle-7c5cbf?style=for-the-badge&logoColor=white)](https://saloncuk.sk/mathle)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 🧮 O hre

**Mathle** je matematická verzia hry Wordle inšpirovaná [Nerdle](https://nerdlegame.com/). Namiesto slov hádáš **matematickú rovnicu** – každý znak zvlášť, vrátane číslic aj operátorov.

Zadaná rovnica musí byť **matematicky správna** – inak ju hra neakceptuje.

```
Príklad tajnej rovnice:  (3+4)*2=14
Tvoj pokus:              2*8-2=14   ← správna rovnica, ale nie je to ono
```

---

## 🎮 Funkcie

- 🔢 **3 obtiažnosti** s rôznou dĺžkou rovnice
- ✅ **Validácia rovníc** – nesprávne rovnice sa neakceptujú
- ⌨️ **Klávesnica na obrazovke** aj fyzická klávesnica
- 📊 **Štatistiky** – počet hier, % výhier, séria
- 🎨 **Animácie** – flip, shake, bounce
- 🌙 **Tmavý dizajn** konzistentný s ostatnými hrami na saloncuk.sk
- 📱 **Responzívny** – funguje na mobile aj desktope

---

## 📊 Obtiažnosti

| Obtiažnosť | Dĺžka | Príklad | Operácie |
|-----------|-------|---------|----------|
| 🟢 **Ľahká** | 5 znakov | `3+4=7` | `+` `-` `*` |
| 🟡 **Stredná** | 7 znakov | `12+5=17` | `+` `-` `*` |
| 🔴 **Ťažká** | 8–9 znakov | `(3+4)*2=14` | `+` `-` `*` `(` `)` |

---

## 🎨 Farebná spätná väzba

| Farba | Význam |
|-------|--------|
| 🟩 **Zelená** | Správny znak na správnom mieste |
| 🟨 **Žltá** | Znak je v rovnici, ale na inom mieste |
| ⬜ **Šedá** | Znak sa v rovnici nenachádza |

---

## ⚙️ Generátor rovníc

Rovnice sú generované náhodne pri každej novej hre podľa šablón:

```javascript
// Ľahká: a OP b = c
generateEasy()  // → "3+4=7", "8-5=3", "2*6=12"

// Stredná: väčšie čísla
generateMedium() // → "12+5=17", "3*8=24", "25-8=17"

// Ťažká: zátvorky a viac operácií
generateHard()   // → "(3+4)*2=14", "2*8+3=19", "5*(6-2)=20"
```

Validácia prebieha bezpečne cez `Function()` – iba matematické znaky sú povolené.

---

## 🗂️ Štruktúra

```
index.html   ← celá hra (HTML + CSS + JS v jednom súbore)
render.yaml  ← konfigurácia pre Render.com
```

---

## 🚀 Spustenie lokálne

```bash
git clone https://github.com/Slavissimo/Mathle.git
cd Mathle
# Otvor index.html v prehliadači
```

---

## 🌐 Nasadenie

Hra je nasadená ako **Static Site** na [Render.com](https://render.com) a dostupná na adrese [saloncuk.sk/mathle](https://saloncuk.sk/mathle) cez Cloudflare Worker routing.

---

<div align="center">

*Súčasť [saloncuk.sk](https://saloncuk.sk) – herného portálu Slava*

<img src="https://capsule-render.vercel.app/api?type=waving&color=7c5cbf&height=100&section=footer" />

</div>
