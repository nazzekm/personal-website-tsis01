# Design source

## Sitemap

```mermaid
flowchart TD
  H[Home / language selector] --> A[About]
  H --> E[Education and coursework]
  H --> P[Projects and achievements]
  H --> I[Interests and work]
  I --> F[Future direction]
  F --> C[GitHub / privacy footer]
```

## Low-fidelity wireframes

### Desktop

```text
+----------------------------------------------------------------------------+
| NM.           About  Education  Projects  Interests            ҚАЗ РУС ENG |
+----------------------------------------------------------------------------+
| Intro, name, short summary, links             | Portrait                    |
| KBTU / field / project years                 |                             |
+----------------------------------------------------------------------------+
| About: headline                               | Bio and tags                 |
+----------------------------------------------------------------------------+
| Education timeline + coursework grid                                       |
+----------------------------------------------------------------------------+
| Wind-turbine project card                     | Taraz experience card        |
+----------------------------------------------------------------------------+
| Interests / work list                          | Future direction             |
+----------------------------------------------------------------------------+
| GitHub link and privacy note                                                |
+----------------------------------------------------------------------------+
```

### Mobile

```text
+--------------------------------------+
| NM.                    Menu  ҚАЗ РУС ENG |
+--------------------------------------+
| Intro, name, summary                  |
| Actions and short facts               |
| Portrait                              |
| About                                 |
| Education timeline                   |
| Coursework grid                       |
| Wind-turbine / Taraz cards            |
| Interests list                        |
| Future direction                      |
| GitHub / privacy note                 |
+--------------------------------------+
```

## Use-case diagram (Mermaid source)

```mermaid
flowchart LR
  V((Visitor)) --> U1[Read portfolio]
  V --> U2[Switch language]
  V --> U3[Navigate to a section]
  V --> U4[Open GitHub profile]
  O((Site owner)) --> U5[Review public facts and photos]
```

## Component diagram (Mermaid source)

```mermaid
flowchart TB
  Browser[Visitor browser]
  HTML[Semantic HTML sections]
  CSS[Responsive CSS]
  JS[Language and mobile navigation]
  DATA[KK / RU / EN content dictionaries]
  IMG[Local photo assets]
  Browser --> HTML
  HTML --> CSS
  HTML --> JS
  JS --> DATA
  HTML --> IMG
```

## Architecture

Static browser application: `index.html` supplies structure, `styles.css` controls responsive presentation, and `script.js` selects localized copy and list data. Photos are local assets. GitHub is an outbound link. There is no backend, database, or authentication.
