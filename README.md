# District Heating & Communal Network Technical Portal

Welcome to the technical documentation and asset reference repository for our district heating and communal heat network infrastructure. 

This repository houses a lightweight, 5-page static web portal designed to provide quick field access to operating benchmarks, riser inspection checklists, valve maintenance schedules, Heat Interface Unit (HIU) diagnostics, and network optimization targets.

---

## 📁 Repository Structure

* **`index.html`** — Main dashboard overview featuring quick-navigation cards and core network operating benchmarks (flow/return temperatures, differential pressure, and VDI 2035 water quality standards).
* **`risers.html`** — Distribution riser inspection checklist (thermal insulation, expansion bellows, automatic air vents, corrosion) and riser asset schedule.
* **`valves.html`** — Technical overview of Differential Pressure Control Valves (DPCVs), Y-strainers, and isolation valves, paired with a preventive maintenance and failure-mode diagnostics matrix.
* **`hius.html`** — Heat Interface Unit (HIU) control specifications (DHW priority, return temperature limiting, MID heat metering) and a field fault-triage table.
* **`strategy.html`** — Three-phase network optimization roadmap and 12-month target Key Performance Indicators (KPIs).

---

## 🚀 Viewing & Hosting via GitHub Pages

Because this portal is built with pure HTML and CSS (zero external dependencies or build steps), you can host it directly from this repository as a live website using **GitHub Pages**:

1. Upload all five `.html` files and this `README.md` into the root folder of your repository.
2. Go to your repository **Settings** tab at the top of the page.
3. In the left sidebar, click **Pages** (under the *Code and automation* section).
4. Under **Build and deployment > Source**, select **Deploy from a branch**.
5. Under **Branch**, select `main` (or `master`) and keep the folder set to `/ (root)`, then click **Save**.
6. Wait 1–2 minutes and refresh the page—GitHub will display your live portal URL at the top of the screen.

---

## 🛠️ Updating the Portal

* **Quick Edits:** Click on any `.html` file in this repository and click the **pencil icon (Edit this file)** in the top-right corner to update asset IDs, temperatures, or notes directly in your browser.
* **Saving Changes:** Scroll to the bottom of the editor and click **Commit changes** to save your update. If GitHub Pages is enabled, your live site will automatically update within a minute or two.

---

## 📋 Technical Standards Referenced

* **CIBSE CP1 (2020):** Heat Networks: Code of Practice for the UK
* **VDI 2035:** Prevention of damage in water heating installations (scale formation and waterside corrosion)
* **MID (Measuring Instruments Directive):** Heat meter accuracy and compliance
