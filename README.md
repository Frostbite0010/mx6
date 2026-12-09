# 6.º Ano – Matemática com o Bento / a Benta (MX6) 🦫👓

[🇵🇹 Português](#-português) · [🇬🇧 English](#-english)

App online: **https://frostbite0010.github.io/mx6/**

---

## 🇵🇹 Português

### O que é
Uma app web offline para ajudar alunos do **6.º ano** a rever e treinar **Matemática** para os testes, seguindo os conteúdos do manual escolar **MX6 (Parte 1)**.

Nasceu como um projeto de apoio ao estudo, pensado especialmente para crianças com dificuldades de aprendizagem (dislexia, disgrafia, PHDA, sobrecarga de memória de trabalho ou ansiedade aos testes) que precisam de mais tempo, menos ruído visual e muito incentivo: perguntas curtas, 2–3 opções claras, folha de regras e dicas acessíveis em qualquer pergunta, voz em português europeu (`pt-PT`) adaptada a expressões matemáticas com velocidade lenta, e zero castigos (sem temporizadores nem "game over"). **O Bento / A Benta** (um castor de óculos — pequeno engenheiro da natureza e símbolo do raciocínio lógico) acompanha o aluno do princípio ao fim; na primeira vez, o aluno escolhe se prefere **o Bento** ou **a Benta** (e pode mudar a qualquer altura no guarda-roupa).

### O que tem
- **3 Unidades completas (21 secções):**
  1. **Unidade 1 — Números naturais:** *Potências (multiplicação, divisão e expoente zero), decomposição em fatores primos, máximo divisor comum (m.d.c.) e mínimo múltiplo comum (m.m.c.)*
  2. **Unidade 2 — Ângulos e rotações:** *Polígonos, ângulos complementares (90°) e suplementares (180°), soma dos ângulos internos (180°) e externos (360°) de um triângulo, reflexão axial, rotação, simetrias e rosáceas*
  3. **Unidade 3 — Operações com frações:** *Frações equivalentes e irredutíveis, adição e subtração, multiplicação e potências de frações, divisão de frações, inverso e expressões numéricas* *(desbloqueável na Área dos pais)*
- **Cada unidade inclui:**
  - **Palavras-chave (4 + 4):** cartões visuais com áudio e prática em blocos curtos de 4 conceitos;
  - **Lições visuais e Prática:** diagramas SVG interativos (grelhas de potências, árvores de fatores primos, ângulos, triângulos, rosáceas, barras e pizzas de frações), *"Truque do Bento / da Benta"*, teste rápido sem estrelas, folha de regras *"Ver a regra"*, escolha múltipla com leitura por opção, escrita tolerante (slots dinâmicos, `+1 letra/dígito`, 1 tentativa extra em erros por 1 caráter e modo *"Usar peças"*) e ordenação com destaque verde/âmbar;
  - **Leitura interativa:** problemas do dia a dia frase a frase com áudio (*A Loja de Conchas*, *Azulejos e Rosáceas*, *A Compota da Laís*), **Foco de leitura** (atenua as linhas à volta) e botão *"Ver a frase no texto"*;
  - **Eu Explico (Escrever):** escrita guiada de raciocínio matemático com inícios de frase, banco de palavras com áudio, **Modo passo a passo**, lista de verificação com ✓ verdes em tempo real, gravador de voz privado offline e exemplo de resposta.
- **Desafios:** repetição espaçada — as perguntas falhadas à primeira regressam até acertar 2 vezes seguidas.
- **Jogos de prémio** (sem temporizador nem derrotas): **Pares Matemáticos**, **Rebentar Balões** e **Roda dos Prémios**.
- **Guarda-roupa, Quarto, 18 Cartas de Curiosidades Matemáticas e 24 Medalhas:** recompensas com moedas ganhas ao estudar, ao recuperar erros (*"Grande recuperação!"*) e com sequências com escudos.
- **Área dos pais** (protegida por PIN de 4 dígitos, predefinido `1234`, com bloqueio progressivo): sessões concluídas, percentagem de acertos à primeira, perguntas mais difíceis, histórico, textos escritos, abrir/fechar unidades e relatório pronto a partilhar por WhatsApp ou email.
- **Modo claro e modo escuro** (`☀️ / 🌙`), layout adaptado para **vertical e horizontal** em telemóvel, tablet e PC, com fontes amigas da leitura (**Lexend** e **Baloo 2**).
- **100% offline (PWA):** pode ser instalada no tablet como uma app.

### Privacidade
Não há contas, publicidade nem recolha de dados. O progresso, as estrelas, o histórico e o código dos pais ficam **guardados apenas no próprio dispositivo** (`localStorage` sob a chave `bento_mat6_v1`, isolada de outras apps). Nada é enviado para nenhum servidor.

### Instalar no tablet (Android / Family Link)
1. Se o Chrome da criança só permite sites aprovados, aprova o endereço na app Family Link → Controlos → Google Chrome → Sites aprovados.
2. Abre `https://frostbite0010.github.io/mx6/` no Chrome do tablet.
3. Menu (⋮) → **Instalar app** (ou *Adicionar ao ecrã principal*).
4. Abre uma vez com internet; depois funciona totalmente offline.

### Atualizar
1. Atualiza `index.html` no repositório.
2. Incrementa `VERSION` em `sw.js` (por exemplo, `bento-mat6-v2` → `bento-mat6-v3`).
3. O tablet recebe automaticamente a nova versão da próxima vez que abrir com internet, mantendo todo o progresso.

### Ficheiros
| Ficheiro | Função |
|---|---|
| `index.html` | Toda a app: conteúdos MX6, diagramas e mascote SVG, estilos e código |
| `sw.js` | Cache offline (Service Worker) |
| `manifest.webmanifest` | Nome, ícones e cores da app instalada |
| `icons/` | Ícones da app (Bento de óculos) |

### Nota
Projeto educativo pessoal e sem fins comerciais, criado para apoiar o estudo de Matemática do 6.º ano em Portugal.

---

## 🇬🇧 English

### What it is
An offline-first study web app designed to help **6th-grade students in Portugal** (ages 11–12), especially learners with learning difficulties (dyslexia, dysgraphia, ADHD, working-memory load, test anxiety), practice **Matemática** following the **MX6 (Parte 1)** textbook.

Built with low cognitive load, dyslexia-friendly typography (**Lexend** + **Baloo 2**), math-aware European Portuguese (`pt-PT`) read-aloud with slow/normal speed toggle, zero timers, and zero punishment. **Bento / Benta** (a beaver with glasses — nature's engineer and mascot of logical math thinking) accompanies the student throughout, selectable as boy (*o Bento*) or girl (*a Benta*).

### Features
- **3 Complete Curriculum Units (21 sections):**
  1. **Unidade 1 — Natural Numbers:** *Powers (multiplication, division, zero exponent), prime factorization, GCD (`m.d.c.`), and LCM (`m.m.c.`)*
  2. **Unidade 2 — Angles & Rotations:** *Polygons, complementary (90°) and supplementary (180°) angles, triangle interior (180°) and exterior (360°) angle sums, reflection, rotation, symmetry, and rosettes*
  3. **Unidade 3 — Operations with Fractions:** *Equivalent and irreducible fractions, addition & subtraction, multiplication & fraction powers, division, reciprocals, and numeric expressions* *(unlockable in the Parents' Area)*
- **Each unit includes:**
  - **Chunked Key Terms (4 + 4)** with audio flashcards and 4-item practice batches;
  - **Step-by-step Visual Lessons** with custom inline SVG diagrams (power grids, factor trees, angles, triangles, rosettes, fraction bars, and pizzas), memory tricks, no-stakes quick checks, inline *"Ver a regra"* cheat sheets, multiple choice with per-option TTS, forgiving typing (dynamic slots, `+1` progressive hint, free 1-char near-miss retry, and tile mode), and step ordering;
  - **Interactive Reading** with sentence-by-sentence TTS, **Reading Focus** mode, and *"Ver a frase no texto"* evidence modal;
  - **Scaffolded Math Explanations ("Eu Explico")** with sentence starters, audio word bank, **Step-by-step mode**, live green-tick checklist, private offline voice recorder, and model answer.
- **Spaced-Repetition Challenges (`Desafios`), Zero-Timer Reward Games** (*Memory Pairs*, *Balloon Pop*, *Prize Wheel*), **Wardrobe, Room, 18 Math Fact Cards, 24 Badges, Streaks with Shields**, and a **PIN-protected Parents' Area** with unit lock/unlock controls and 1-click WhatsApp/email progress reports.
- **Warm Light & Dark Mode** (`☀️ / 🌙`), responsive portrait & landscape layout across mobile, tablet, and desktop, and **100% Offline PWA** installable on Android tablets / Family Link.

### Privacy
No accounts, no ads, no tracking, no backend. All progress and the parents' PIN live strictly on the device in `localStorage` (`bento_mat6_v1`), isolated from other apps on the same GitHub Pages domain.

### Updating
1. Update `index.html`.
2. Bump `VERSION` in `sw.js` (e.g., `bento-mat6-v2` → `bento-mat6-v3`).
3. Installed tablets automatically receive the update next time they open online without losing progress.

### Note
Personal, non-commercial educational project created to support 6th-grade Math study in Portugal.
