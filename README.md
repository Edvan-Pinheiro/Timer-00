# Timer 00

<p align="center">
  <img src="./docs/assets/banner_hero_1600x900.png" alt="Timer 00 - Cronometro Regressivo de Foco por Atividade" width="100%" />
</p>

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-CSS3%20%2B%20JS%20Puro-00BBFF?style=flat-square" alt="HTML5 CSS3 e JS Puro" />
  <img src="https://img.shields.io/badge/Foco-Presets%201%2F5%2F15%2F25m-401FC1?style=flat-square" alt="Presets rapidos" />
  <img src="https://img.shields.io/badge/Licenca-MIT-0D1117?style=flat-square" alt="Licenca MIT" />
  <a href="https://edvan.org/projetos/timer-00/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Projeto-edvan.org-0088FF?style=flat-square" alt="Pagina no edvan.org" /></a>
</p>

Cronometro regressivo de foco e gestao de tempo por atividade nomeada em HTML, CSS e JavaScript puro sobre fundo vetorial animado (`o.svg`), com algarismos gigantes texturizados em azul cristal (`fundo.jpg`), atalhos rapidos, pausa/retomada, barra de progresso em degrade vermelho-amarelo, alarme sonoro oficial (`alarme.mp3`) e aviso por voz opcional.

---

## O que o projeto entrega

- **Mostrador digital com textura azul cristal:** campos editaveis `HH : MM : SS` responsivos com recorte de imagem (`background-clip: text`), calculo exato por timestamp `Date.now()` (sem atrasar em abas inativas) e atalhos `1 min`, `5 min`, `15 min` e `25 min`.
- **Gestao de foco nomeada com historico local:** associacao do tempo ao titulo da tarefa planejada, registro automatico da ultima atividade concluida em `localStorage` e modal acessivel ao encerrar a contagem.
- **Controles completos de sessao:** botoes **Iniciar**, **Pausar** / **Retomar**, **Resetar** e **Parar alarme**, com tratamento seguro contra `NaN` em campos vazios e reabilitacao automatica para iniciar novas sessoes apos zerar.
- **Alarme sonoro oficial e voz opcional:** reproducao do toque `alarme.mp3` ao fim da contagem e toggle **Voz de aviso** via Web Speech API normalizada (`pt-BR`, `pitch=1`, `rate=1`).
- **Versoes experimentais protegidas:** os arquivos auxiliares `teste22.html` e `testee.html` trazem fila de agendamentos com construcao segura via `textContent` (livre de XSS).

---

## Capturas Reais da Aplicacao

| Tela inicial (Desktop) | Contagem em foco e barra ativa | Modal de conclusao e alarme | Versao mobile 390x844 |
| :---: | :---: | :---: | :---: |
| ![Tela inicial desktop](./docs/prints/01_tela_inicial.png) | ![Contagem em uso](./docs/prints/02_em_uso.png) | ![Modal ao concluir](./docs/prints/03_recursos.png) | ![Mobile responsivo](./docs/prints/04_mobile.png) |

---

## Tecnologias e Estrutura

| Tecnologia | Papel no Projeto |
| :--- | :--- |
| **HTML5 semantico** | Campos `HH:MM:SS`, dialogo modal acessivel e player de audio local |
| **CSS3** | Fundo animado `o.svg`, textura `fundo.jpg` nos digitos, barra degrade e layout responsivo |
| **JavaScript puro** | Temporizador por `Date.now()`, pausa real, persistencia em `localStorage` e TTS opcional |

```text
Timer-00/
├── docs/
│   ├── assets/
│   │   ├── banner_hero_1600x900.png
│   │   ├── icone_512.png
│   │   ├── promo_1x1.png
│   │   └── promo_9x16.png
│   └── prints/
│       ├── 01_tela_inicial.png
│       ├── 02_em_uso.png
│       ├── 03_recursos.png
│       └── 04_mobile.png
├── alarme.mp3
├── fundo.jpg
├── index.html
├── LICENSE
├── o.svg
├── README.md
├── teste22.html
└── testee.html
```

---

## Como Executar Localmente

1. Clone o repositorio:

```bash
git clone https://github.com/Edvan-Pinheiro/Timer-00.git
cd Timer-00
```

2. Inicie um servidor HTTP local (para garantir o carregamento de `alarme.mp3`, `o.svg` e `fundo.jpg`):

```bash
python3 -m http.server 8000
```

3. Acesse `http://localhost:8000` no navegador.

---

## Demonstracao e Portfolio

- **Pagina do Projeto:** [https://edvan.org/projetos/timer-00/](https://edvan.org/projetos/timer-00/)
- **Aplicacao Web Original:** [https://edvan.org/projetos/projeto/timer00/](https://edvan.org/projetos/projeto/timer00/)
- **Portfolio Oficial:** [https://edvan.org](https://edvan.org)

---

## Licenca

Distribuido sob a licenca **MIT**. Consulte [LICENSE](./LICENSE) para mais detalhes.

---

Desenvolvido por **[Edvan Pinheiro](https://edvan.org)** · [contato@edvan.org](mailto:contato@edvan.org)
