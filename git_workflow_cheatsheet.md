# 🚀 Git Cheatsheet pre môj workflow (Solo Developer + AI na GitHube)

Tento dokument sumarizuje, čo sme sa zatiaľ naučili o GITe a ako to súvisí s mojím workflowom, kde **AI commitne/pushne kód priamo na GitHub** a ja si ho ťahám na svoj počítač, kontrolujem a prípadne pridávam vlastné zmeny.

---

## 🔑 Základné príkazy, ktoré používam najviac

### 📥 Stiahnutie projektu
```powershell
git clone <repo-url>
```
➡️ Len raz na začiatku, keď si prvýkrát stiahnem repozitár od AI.

---

### 🔄 Každý deň / pred prácou
```powershell
git pull
```
➡️ Stiahne nové zmeny z GitHubu (od AI alebo odo mňa, ak som pushol z iného PC).

---

### 📊 Kontrola stavu
```powershell
git status
```
➡️ Zobrazí, ktoré súbory som zmenil.

```powershell
git log --oneline --graph --decorate -n 10
```
➡️ Rýchly prehľad posledných commitov (vidím, čo pridalo AI).

---

### ✏️ Moje zmeny
```powershell
git add .
git commit -m "Moje zmeny"
```
➡️ Uložím svoje úpravy.

---

### 🚀 Odoslanie na GitHub
```powershell
git push
```
➡️ Pushnem moje zmeny späť na GitHub.

---

### ⚠️ Konflikty a špeciálne situácie

#### 📝 Ak AI zmenilo súbor, ktorý som menil aj ja
```powershell
git pull --rebase
```
➡️ Stiahne zmeny a pokúsi sa zaradiť moje úpravy navrch.

Ak nastane konflikt:
```powershell
git add .
git rebase --continue
```

---

#### 🔒 Ak chcem svoje zmeny odložiť (nechcem ich commitovať hneď)
```powershell
git stash
git pull origin main
git stash pop
```

---

#### ❌ Ak svoje zmeny chcem zahodiť
```powershell
git reset --hard HEAD
git pull origin main
```

---

## 📌 Praktický príklad (chyba pri `git pull`)

### Situácia:
```powershell
PS C:\Users\parni\equity-tracker\equity-tracker-mobile> git pull origin main
From https://github.com/Branislavp12/equitymobileapp
 * branch            main       -> FETCH_HEAD
Updating 0471c0f..87eaf18
error: Your local changes to the following files would be overwritten by merge:
        package-lock.json
        package.json
Please commit your changes or stash them before you merge.
Aborting
```

### Vysvetlenie:
- Mám **necommitnuté zmeny** v `package.json` a `package-lock.json`.
- Git nechce, aby sa prepísali novými z GitHubu → zastavil pull.

### Riešenia:
1. **Ak chcem svoje zmeny zachovať** → commit:
```powershell
git add .
git commit -m "Moje lokálne zmeny"
git pull origin main
```

2. **Ak chcem zmeny odložiť** → stash:
```powershell
git stash
git pull origin main
git stash pop
```

3. **Ak chcem zmeny zahodiť**:
```powershell
git reset --hard HEAD
git pull origin main
```

---

## 🧭 Môj rýchly workflow (cyklus)

1. Stiahni zmeny od AI:
```powershell
git pull
```

2. Skontroluj a spusti projekt:
```powershell
git status
```

3. Urob svoje zmeny:
```powershell
git add .
git commit -m "Moje úpravy"
```

4. Pošli späť na GitHub:
```powershell
git push
```

---

## ✅ Najpoužívanejšie príkazy (TOP 8 pre mňa)

- `git pull`
- `git status`
- `git add .`
- `git commit -m "message"`
- `git push`
- `git log --oneline -n 10`
- `git reset --hard HEAD`
- `git pull --rebase`

---
