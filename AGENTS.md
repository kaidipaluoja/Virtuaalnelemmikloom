# AGENTS.md – Virtuaalse lemmiklooma arendusreeglid

## 1. Projekti kirjeldus

Projekti nimi on **Minu 3D lemmikloom**.

Projekti eesmärk on luua 3D-veebimäng, kus kasutaja saab valida kassi või koera ning tema eest hoolitseda.

Mängu arendamiseks kasutan HTML-i, CSS-i, JavaScripti ja Three.js-i.

## 2. Issue'd ja vastuvõtukriteeriumid

Enne uue funktsiooni arendamist loon GitHubis issue.

Iga issue peab sisaldama:
- Funktsiooni või probleemi kirjeldust.
- Selgitust, miks muudatust vaja on.
- Vastuvõtukriteeriume, mille järgi saab kontrollida, kas töö on valmis.

Issue suletakse alles siis, kui kõik vastuvõtukriteeriumid on täidetud.

## 3. Connextra vormis pealkirjad ja veateated

Uute funktsioonide kirjeldamiseks kasutan Connextra vormi:

**Kasutajana soovin [tegevus], et [eesmärk].**

Näide:

Kasutajana soovin muuta oma lemmiklooma nime, et saaksin talle hiljem uue nime panna.

Veateated peavad olema lihtsad ja arusaadavad.

Näited:
- „Palun sisesta lemmiklooma nimi!“
- „Sul ei ole piisavalt münte!“
- „Nimi peab olema 1–20 tähemärki pikk!“

Veateated peavad selgitama, mis läks valesti ja mida kasutaja saab teha.

## 4. Duplikaatide kontrollimine

Enne uue issue loomist kontrollin, kas sama probleem või funktsioon on juba olemas.

Enne uue funktsiooni programmeerimist kontrollin ka olemasolevat koodi, et vältida samade funktsioonide kordamist.

## 5. Eraldi tööharude kasutamine

Iga uue funktsiooni jaoks loon eraldi GitHubi tööharu.

Näited:
- `feature/nime-muutmine`
- `feature/lemmikloomapood`
- `feature/3d-animatsioonid`
- `fix/salvestamise-viga`

Peamisesse `main` harusse lisan ainult kontrollitud ja töötavad muudatused.

## 6. Muudatuste testimine ja ühendamine

1. Loon uue issue.
2. Kontrollin võimalikke duplikaate.
3. Loon eraldi tööharu.
4. Programmeerin uue funktsiooni.
5. Testin, kas funktsioon töötab.
6. Loon Pull Requesti.
7. Kontrollin vastuvõtukriteeriume.
8. Pärast kinnitamist ühendan muudatused ühe commit'ina `main` harusse (Squash and merge).
9. Saadan muudatused GitHubi.
10. Sulgen issue, kui see ei sulgunud automaatselt.
11. Kustutan mittevajaliku tööharu.

## 7. Tegevuslogi

Projekti arendamise tegevusi salvestan faili `logi.md`.

GitHub Actions lisab logisse commit'ide kuupäevad, autorid ja muudatuste kirjeldused.

Kasutan logi projekti edenemise jälgimiseks ja päevakokkuvõtete koostamiseks.

## 8. Projekti valmisoleku kontrollimine

Enne muudatuste kinnitamist kontrollin, et:
- 3D-kass ja 3D-koer töötavad.
- Looma saab toita, pesta, silitada ja magama panna.
- Mängimise eest saab münte.
- Mütsipood töötab.
- Lemmiklooma nime saab muuta.
- Mängu andmed salvestuvad.
- Uued muudatused ei riku olemasolevaid funktsioone.
