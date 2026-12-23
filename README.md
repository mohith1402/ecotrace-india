# EcoTrace India

A carbon footprint calculator built around Indian households: two-wheelers, LPG cylinders, regional electricity grids and local diets.

![EcoTrace dashboard showing a 2.69 tonne footprint](docs/screenshot.jpg)

**JavaScript · HTML · CSS · Chart.js · Express · Docker**

**[Open the live demo](https://mohith1402.github.io/ecotrace-india/)**

## The problem

Many carbon calculators assume a Western lifestyle. EcoTrace starts with inputs that matter in India, such as your electricity bill in rupees and the grid region you live in.

## What it does

- **Calculator:** covers travel, home energy, diet and waste, and updates as you type.
- **Dashboard:** compares your footprint with the national average and breaks it down by category.
- **Action Center:** tracks daily habits, with points, levels and badges.
- **Simulator:** projects your footprint over five years as you change your habits.
- **EcoBuddy:** a rule-based assistant that suggests actions for your largest source of emissions. It runs in the browser, with no API key.

## Assumptions

| Input | Value used |
|---|---|
| Grid intensity (kg CO₂/kWh) | South 0.72, West 0.80, North 0.82, East 0.89, Northeast 0.35 |
| Petrol two-wheeler | 0.05 kg CO₂/km |
| Electric two-wheeler | 0.015 kg CO₂/km |
| LPG cylinder (14.2 kg) | 42.5 kg CO₂ |
| Electricity tariff | ₹7 per kWh |

Electricity and LPG emissions are divided by household size. Results are estimates.

## Run it locally

Open `index.html` in a browser, or run it with Node.js:

```bash
git clone https://github.com/mohith1402/ecotrace-india.git
cd ecotrace-india
npm install
npm start
```

Then open http://localhost:8080. A `Dockerfile` is included for container hosting.

## Tests

```bash
npm test
```

The tests check the emission calculations, the assistant's replies, the simulator and the page's accessibility markup.

Built for the Hack2Skill PromptWars challenge.
