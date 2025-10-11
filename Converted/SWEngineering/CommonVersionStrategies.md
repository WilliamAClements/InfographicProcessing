# 🧩 Common Versioning Strategies  
*By ByteByteGo*

---

## 🧠 1. Semantic Versioning  
**Format:** `MAJOR.MINOR.PATCH`  

**Examples:** Node.js • React • Laravel • Kubernetes  

**Explanation:**  
- **Major (🔴):** Breaking changes  
- **Minor (🟢):** New features, backward compatible  
- **Patch (🟣):** Bug fixes  
- **Pre-release (🧪):** Optional — e.g., `-alpha`, `-beta`  
- **Build (⚙️):** Optional — e.g., `+123ab`  

**Example Version:**  
`v2.5.1-alpha+123ab`  

---

## 📅 2. Calendar Versioning  
**Format:** `YYYY.MM` or `YY.MM.PATCH`  

**Examples:** Ubuntu • JetBrains • PyCharm • IntelliJ  

**Explanation:**  
- **Year (📆):** Release year (e.g., `24`)  
- **Month (🗓️):** Release month (e.g., `11`)  
- **Patch (🧩):** Optional incremental fix release  

**Example Version:**  
`24.11.1`  

---

## 🔢 3. Sequential Versioning  
**Format:** `v1`, `v2`, `v3`, …  

**Examples:** AutoCAD • Photoshop • Microsoft Office  

**Explanation:**  
Simple linear progression with each new version incremented numerically.  
Ideal when major updates are clear milestones.  

**Example Sequence:**  
`v1 → v2 → v3 → ...`  

---

## 🌐 4. API Versioning  
**Format:** `MyAPI-Version: 1.1`  

**Examples:** GitHub • Stripe  

**Explanation:**  
Several ways to specify API versioning:  

### 🟠 Request Parameter Versioning  
