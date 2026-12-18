# Exercici pràctic: publicar el Javadoc amb GitHub Pages


A les sessions anteriors de GitHub Actions vam fer que, a cada canvi, el servidor **construís** el projecte, en **publiqués** una *release* i ens **avisés** per Telegram. En aquesta sessió tancarem el tema amb **una integració nova: GitHub Pages**.

L'objectiu: que cada vegada que pugem canvis a `main`, GitHub **generi la documentació Javadoc** del projecte i la **publiqui en una pàgina web pública**, amb una adreça que podem visitar i compartir.

> Treballarem sobre el vostre repositori **`exercici-maven`** de la sessió anterior (el projecte multimòdul amb `formatador-text` i `generador-pdf`, amb el Maven Wrapper). No cal tocar gens el codi Java: només afegirem configuració de Maven i un workflow nou.

---

## Què treballarem

Consolidarem coses que ja hem practicat (jobs, passos, `permissions`, artefactes) i n'afegirem de noves:
- un workflow amb **dos jobs encadenats** (`needs:`): un construeix, l'altre desplega;
- els **permisos** especials que demana Pages i què és un **`environment`**;
- la generació de **Javadoc agregat** d'un projecte multimòdul.

---

## Part 0 — Requisits (5 min)

- El repositori `exercici-maven` ha de ser **públic** (Pages és gratuït en repositoris públics).
- Has de tenir-hi el **Maven Wrapper** (`mvnw`, `mvnw.cmd`, `.mvn/`). Si no hi és, afegeix-lo amb `mvn -N wrapper:wrapper` i puja'l.

---

## Part 1 — Generar el Javadoc en local (15 min)

Primer fem-ho a la teva màquina, per entendre què publicarem.

El **Javadoc** és la documentació HTML que es genera automàticament a partir dels comentaris `/** ... */` del codi. En un projecte multimòdul volem un **únic lloc web** que inclogui tots dos mòduls: això ho fa el goal **`javadoc:aggregate`**, executat des del projecte pare.

1. Al **POM pare**, afegeix el `maven-javadoc-plugin` (dins de `<build><pluginManagement><plugins>`), amb la versió fixada i una mica de configuració:

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-javadoc-plugin</artifactId>
  <version>3.12.0</version>
  <configuration>
    <!-- No aturis la generació per avisos de format als comentaris -->
    <doclint>none</doclint>
    <doctitle>exercici-maven API</doctitle>
    <windowtitle>exercici-maven API</windowtitle>
  </configuration>
</plugin>
```

> La configuració `doclint=none` evita que un comentari Javadoc incomplet (per exemple, un `@param` que falta) faci fallar tota la generació. En un projecte real és habitual posar-ho mentre la documentació no està polida.

2. Genera el Javadoc des de l'arrel:

```
mvnw -B clean javadoc:aggregate        (a cmd)
./mvnw -B clean javadoc:aggregate      (a PowerShell / Linux / Mac)
```

3. **Localitza on s'ha generat.** Busca el fitxer `index.html` de la documentació dins de la carpeta `target` del projecte pare i obre'l al navegador. Comprova que hi surten les classes **dels dos mòduls** (`edu.llibreries.text` i `edu.llibreries.pdf`...).

> ⚠️ Apunta't bé **la ruta exacta** on ha quedat el `index.html`: la necessitaràs al workflow, i no és la que diuen molts tutorials antics. Pista: no és `target/site/...`.

---

## Part 2 — Activar GitHub Pages (5 min)

Al repositori, a **Settings → Pages**, a l'apartat **Build and deployment**, canvia **Source** a **GitHub Actions**.

Això li diu a GitHub que la pàgina no vindrà d'una branca, sinó d'un workflow (el que faràs ara). No cal triar res més.

---

## Part 3 — El workflow (25 min)

Crea el fitxer `.github/workflows/javadoc.yml`. T'anirem guiant per blocs; al final tens la llista del que ha de contenir.

### Quan s'executa i amb quins permisos

```yaml
name: Javadoc

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false
```

- **`permissions`**: desplegar a Pages necessita permisos que per defecte no es tenen. `pages: write` per publicar, i `id-token: write` perquè GitHub pugui identificar de forma segura qui desplega (un *token* temporal d'un sol ús). És el principi de **mínim privilegi**: només els permisos que calen.
- **`concurrency`**: si fas dos *push* seguits, evita que dos desplegaments es trepitgin.

### Job 1: construir el Javadoc

Un job `build` en `ubuntu-latest` que:
1. descarrega el codi (`actions/checkout@v7`);
2. instal·la el **JDK 17** (`actions/setup-java@v6`, `distribution: temurin`, `cache: maven`);
3. genera el Javadoc: `./mvnw -B clean javadoc:aggregate`;
4. prepara Pages (`actions/configure-pages@v6`);
5. puja el Javadoc com a artefacte de Pages amb `actions/upload-pages-artifact@v5`, indicant a `path:` **la carpeta que has trobat a la Part 1**.

### Job 2: desplegar

Un job `deploy` que **no comença fins que `build` acaba**. Aquí hi ha el concepte nou:

```yaml
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.desplega.outputs.page_url }}
    steps:
      - name: Desplega a GitHub Pages
        id: desplega
        uses: actions/deploy-pages@v5
```

- **`needs: build`** crea la dependència entre jobs: `deploy` espera `build`. (Fins ara tots els teus workflows tenien un sol job.)
- **`environment`** associa el desplegament a l'entorn `github-pages` i recull la **URL** publicada, que veuràs a la pàgina de l'execució.

> Les versions de les actions (`@v7`, `@v6`, `@v5`...) són les vigents quan s'ha escrit l'exercici. Si alguna ha quedat enrere, busca-la al GitHub Marketplace.

---

## Part 4 — Provar-ho i enllaçar-ho (10 min)

1. Fes *commit* i *push* del POM i del workflow a `main`.
2. Ves a la pestanya **Actions** i mira com s'executen els dos jobs, un darrere l'altre.
3. Quan acabin, obre la **URL** (la trobaràs a la sortida del job `deploy`, i també a **Settings → Pages**). Serà de la forma `https://<usuari>.github.io/exercici-maven/`.
4. Afegeix l'enllaç al teu `README.md`, perquè sigui fàcil de trobar:

```markdown
## Documentació
[Javadoc](https://<usuari>.github.io/exercici-maven/)
```

---

## Reptes opcionals (si et sobra temps)

1. **Publicar només en les versions.** Fes que el Javadoc es publiqui només quan es crea un *tag* `v*` (com la *release*), en lloc de a cada *push*. Pista: `on: push: tags`.
2. **Una portada.** Genera un `index.html` propi amb el nom del projecte i un enllaç a `apidocs/`, i publica'l al costat del Javadoc, de manera que l'arrel del lloc sigui una petita portada.
3. **Pont amb el gener.** Quan comencem *testing*, aquest mateix patró servirà per publicar també l'informe de cobertura al costat del Javadoc. Pensa com ho encaixaries.

---

## Com saber que ho has fet bé (autocomprovació)

- [ ] `mvnw javadoc:aggregate` genera un `index.html` amb les classes dels **dos** mòduls.
- [ ] A **Settings → Pages**, Source = **GitHub Actions**.
- [ ] El workflow té **dos jobs** i `deploy` fa `needs: build`.
- [ ] Hi ha el bloc `permissions` amb `pages: write` i `id-token: write`.
- [ ] L'execució acaba en verd i la **URL pública** mostra el teu Javadoc.
- [ ] El `README.md` enllaça la documentació.

## Què lliurar

- L'enllaç al teu repositori i la **URL pública** del Javadoc.
- Una captura de la pestanya **Actions** amb els dos jobs (`build` → `deploy`) en verd.
- Una frase: quina ruta tenia el Javadoc generat i per què el `path:` del workflow havia d'apuntar-hi.
