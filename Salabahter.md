````markdown
# 📝 Virtual Environment Cheat Sheet (Windows & Linux/macOS)

## 1️⃣ Kreiranje virtualnog okruženja
```bash
python -m venv venv
````

> `venv` je folder za okruženje (možeš promijeniti ime).

---

## 2️⃣ Aktivacija

### Linux / macOS

```bash
source venv/bin/activate
```

### Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

> Ako PowerShell baca grešku zbog Execution Policy:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Windows CMD

```cmd
venv\Scripts\activate
```

> Nakon aktivacije prompt izgleda ovako: `(venv) C:\tvoj\folder>`

---

## 3️⃣ Deaktivacija

```bash
deactivate
```

---

## 4️⃣ Instalacija paketa

```bash
pip install naziv_paketa
```

---

## 5️⃣ Spremanje i učitavanje dependencies

### Spremanje

```bash
pip freeze > requirements.txt
```

### Učitavanje

```bash
pip install -r requirements.txt
```

---

✅ Savjet: uvijek koristi **venv** za svaki projekt da ne bušiš globalni Python i da ti dependencies budu uredni.

```

```
