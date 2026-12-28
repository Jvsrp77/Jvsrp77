## João Victor Rocha

Estudante de Engenharia da Computação na **Univap** (São José dos Campos, SP) e Estagiário de Tecnologia na **MaiorH**.

Trabalho com automação de processos, pipelines de dados e visão computacional — tirando trabalho manual repetitivo do caminho das pessoas.

### O que eu construo hoje

- **Pipelines em Python que rodam sozinhos.** Rotinas agendadas no servidor da empresa, com execução diária, que extraem dados do ERP e mantêm os relatórios atualizados sem ninguém apertar nada.
- **Dashboards gerenciais.** Um arquivo HTML único, com filtros dinâmicos, mapa do Brasil clicável e cards de indicadores para a diretoria — gerado direto da extração do ERP.
- **Sites institucionais.** Dois sites no ar, do layout à publicação — [América Talentos Humanos](https://americath.com.br) e [RHMaior Consulting](https://glowing-pithivier-f2a82e.netlify.app).
- **Micro-SaaS** integrado ao marketplace do Mercado Livre, em TypeScript.
- **Tour virtual 360°** de imóveis a partir de fotos de celular: costura de panorama, mapa de profundidade e visualizador com deslocamento.
- **Sistemas embarcados em C.** Robô autônomo em ESP32 com ESP-IDF e FreeRTOS: leitura de sensores em tarefas concorrentes, acionamento de motores por PWM e lógica de prioridade para a borda da arena.

### Projetos públicos

| Projeto | O que faz | Stack |
|---|---|---|
| [**site-america-talentos-humanos**](https://github.com/Jvsrp77/site-america-talentos-humanos) | Site institucional e plataforma de recrutamento da América Talentos Humanos — vagas, candidatura online e painel administrativo. [Ver site](https://americath.com.br) | HTML, CSS, JavaScript, Supabase |
| [**site-rhmaior-consulting**](https://github.com/Jvsrp77/site-rhmaior-consulting) | Site institucional e plataforma de recrutamento da RHMaior Consulting — vagas, candidatura online e painel administrativo. [Ver site](https://glowing-pithivier-f2a82e.netlify.app) | HTML, CSS, JavaScript, Supabase |
| [**tour-virtual-360**](https://github.com/Jvsrp77/tour-virtual-360) | Tour virtual 360° de imóveis a partir de fotos de celular: costura de panorama, mapa de profundidade e visualizador com deslocamento. | Python |
| [**formacerta-pwa**](https://github.com/Jvsrp77/formacerta-pwa) | Analisa a execução de exercícios em tempo real por visão computacional, detectando pontos corporais no navegador. Projeto acadêmico de visão computacional. | JavaScript, MediaPipe Pose, PWA |
| [**robo-scanner-dou**](https://github.com/Jvsrp77/robo-scanner-dou) | Monitora publicações do Diário Oficial da União: lê PDFs em memória, processa até 400 páginas em paralelo e gera relatórios estruturados. | Python, PyMuPDF, Pandas, ThreadPoolExecutor |
| [**controle_estoque_maui**](https://github.com/Jvsrp77/controle_estoque_maui) | Aplicação multiplataforma de controle de estoque. | C#, .NET MAUI |
| [**Capivara-inator20000**](https://github.com/Jvsrp77/Capivara-inator20000) | Robô de sumô autônomo em ESP32: dois sonares, sensores de borda com prioridade sobre o resto e ponte H com PWM. Inclui relatório técnico da depuração de hardware. | C, ESP-IDF, FreeRTOS |

Parte do trabalho citado acima é de código proprietário e não está publicada aqui.

### Tecnologias

**Linguagens:** Python · Java · JavaScript · TypeScript · C# · C · SQL · VBA
**Bibliotecas e frameworks:** Pandas · PyMuPDF · openpyxl · MediaPipe · .NET MAUI · Spring Boot · ESP-IDF · FreeRTOS
**Dados e infraestrutura:** MySQL · ETL · rotinas agendadas em servidor · Git · Excel avançado (macros)

### Formação e pesquisa

- **Engenharia da Computação** — Universidade do Vale do Paraíba (Univap), conclusão prevista para 2028
- **XXX INIC** — Encontro Latino Americano de Iniciação Científica (2026). Primeiro autor do artigo *"FormaCerta AI: aplicativo web para análise biomecânica de exercícios em tempo real via visão computacional"* — [PDF](https://github.com/Jvsrp77/formacerta-pwa/blob/master/documentacao/artigo-inic-2026.pdf)
- **XXIX INIC** — Encontro Latino Americano de Iniciação Científica (2025). Coautor e apresentador do artigo *"Evolução dos Processadores de Computadores Pessoais: Uma Análise Quantitativa de 1998 a 2019"*

### Trabalho de Graduação (2027)

**Carro autônomo com navegação por visão computacional: detecção de falha de percepção e degradação segura.** Pré-proposta aprovada sem ressalvas pelo NDE em dezembro de 2026.

Além de detectar faixas, pedestres e obstáculos, o sistema estima a confiança da própria percepção a partir de sinais de coerência — estabilidade temporal entre quadros, consistência geométrica após correção de perspectiva e divergência entre um detector clássico e um neural — e degrada o comportamento de forma graduada quando essa confiança cai: reduz a velocidade, mantém a última trajetória válida por um intervalo curto e, em perda persistente, para e sinaliza.

A camada de atuação embarcada tem origem no [Capivara-inator 20000](https://github.com/Jvsrp77/Capivara-inator20000).

### Contato

[LinkedIn](https://www.linkedin.com/in/joao-victor-pinho)

---

<details>
<summary><b>English</b></summary>

<br>

Computer Engineering undergraduate at **Univap** (São José dos Campos, Brazil) and Technology Intern at **MaiorH**.

I build process automation, data pipelines and computer vision tools — taking repetitive manual work off people's hands.

**What I build**

- Scheduled Python pipelines running unattended on a company server, pulling data from the ERP and keeping reports current with no manual step.
- Management dashboards delivered as a single self-contained HTML file, with dynamic filters, a clickable map of Brazil and executive KPI cards.
- Two institutional websites, from layout to launch — [América Talentos Humanos](https://americath.com.br) and [RHMaior Consulting](https://glowing-pithivier-f2a82e.netlify.app).
- A micro-SaaS product integrated with the Mercado Livre marketplace (TypeScript).
- A 360° virtual property tour built from ordinary phone photos: panorama stitching, depth mapping and a viewer with parallax movement.
- Embedded systems in C: an autonomous ESP32 robot on ESP-IDF and FreeRTOS, with concurrent sensor tasks, PWM motor control and edge detection taking priority over everything else.

**Public projects**

- [**site-america-talentos-humanos**](https://github.com/Jvsrp77/site-america-talentos-humanos) — institutional website and recruitment platform: job listings, online applications and an admin panel. *HTML, CSS, JavaScript, Supabase*
- [**site-rhmaior-consulting**](https://github.com/Jvsrp77/site-rhmaior-consulting) — institutional website and recruitment platform: job listings, online applications and an admin panel. *HTML, CSS, JavaScript, Supabase*
- [**tour-virtual-360**](https://github.com/Jvsrp77/tour-virtual-360) — 360° virtual property tour from ordinary phone photos: panorama stitching, depth mapping and a parallax viewer. *Python*
- [**formacerta-pwa**](https://github.com/Jvsrp77/formacerta-pwa) — progressive web app that analyzes exercise form in real time through computer vision, using MediaPipe Pose for in-browser body-landmark detection. Academic computer-vision project. *JavaScript*
- [**robo-scanner-dou**](https://github.com/Jvsrp77/robo-scanner-dou) — automated monitor for the Brazilian Federal Official Gazette: reads PDFs in memory, processes up to 400 pages concurrently and generates structured reports. *Python, PyMuPDF, Pandas*
- [**controle_estoque_maui**](https://github.com/Jvsrp77/controle_estoque_maui) — cross-platform inventory management application. *C#, .NET MAUI*
- [**Capivara-inator20000**](https://github.com/Jvsrp77/Capivara-inator20000) — autonomous ESP32 sumo robot: dual ultrasonic sensors, edge detection that pre-empts everything else, and PWM motor control over an H-bridge. Includes a technical report on the hardware debugging. *C, ESP-IDF, FreeRTOS*

Some of the work described above is proprietary and is not published here.

**Stack:** Python · Java · JavaScript · TypeScript · C# · C · SQL · VBA · MySQL · Git

**Education:** B.Eng. Computer Engineering, Univap — expected 2028. Two papers at the Latin American Meeting of Undergraduate Research: lead author on a real-time biomechanical analysis system (XXX INIC, 2026) and co-author on a quantitative study of processor evolution (XXIX INIC, 2025).

**Final-year project (2027):** *Vision-based autonomous car: perception-failure detection and graceful degradation.* Beyond detecting lanes, pedestrians and obstacles, the system estimates the confidence of its own perception from coherence signals and degrades its behaviour in steps when that confidence drops. Proposal approved without reservations in December 2026.

**Contact:** [LinkedIn](https://www.linkedin.com/in/joao-victor-pinho)

</details>
