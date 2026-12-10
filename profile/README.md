<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/banner.svg" alt="C4 Labs: ferramentas abertas para transformar Android velho em servidor" width="100%">

<br>

[![headless-lab](https://img.shields.io/github/v/release/C4-Labs/headless-lab?style=for-the-badge&label=headless-lab&color=3dff9a&labelColor=0b1220&logo=android&logoColor=3dff9a)](https://github.com/C4-Labs/headless-lab/releases/latest)
[![Documentação](https://img.shields.io/badge/docs-c4labs.fefeh.fun-f472b6?style=for-the-badge&logo=materialformkdocs&logoColor=white&labelColor=0b1220)](https://c4labs.fefeh.fun)
[![Licença MIT](https://img.shields.io/github/license/C4-Labs/headless-lab?style=for-the-badge&color=8b98a5&labelColor=0b1220)](https://github.com/C4-Labs/headless-lab/blob/master/LICENSE)

[**Projetos**](#-projetos) · [**Princípios**](#%EF%B8%8F-princípios) · [**Participe**](#-participe) · [**Quem faz**](#-quem-faz) · [**English**](#-in-english)

</div>

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/divider.svg" alt="" width="100%" height="6">

Ferramentas abertas para transformar **Android antigo em servidor headless**: Termux, root (Magisk), pouca RAM e muito cuidado com o que pode dar errado.

O celular parado na gaveta ainda tem CPU, RAM, Wi-Fi e uma bateria que funciona como nobreak. Só falta tirar a interface do caminho, e fazer isso **sem medo de quebrar o aparelho**.

## 🧪 Projetos

### [headless-lab](https://github.com/C4-Labs/headless-lab)

Gerenciador de apps, ZRAM/swap, bateria, touch e tela para o dia a dia de um servidor em um celular. **11 ferramentas**, documentação em português e inglês, licença MIT.

<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/terminal.svg" alt="Terminal do Termux no Galaxy A03 Core rodando screen-state, battery e appctl" width="640">

<sub>Saídas reais do Galaxy A03 Core, resumidas para caber.</sub>

</div>

- `appctl`: central de apps, com risco em cada item, pacotes críticos bloqueados, backup e `--restore`
- `createswap`: swap e ZRAM com plano na tela, trava de RAM e rollback
- `battery`: bateria completa, com a temperatura lida de várias fontes
- `touch-ctl`, `screen-state` e `screen-toggle`: touch e tela sob controle, inclusive para scripts
- `labpulse`: telemetria com mensagem ao vivo no Discord, alertas e painel web local
- `hl-diag`: relatório do aparelho, com filtro de privacidade, para portar o projeto
- `user-list` e `fk-ctl`: usuários do Android e identidade personalizada do Termux

```bash
git clone https://github.com/C4-Labs/headless-lab.git
cd headless-lab && ./install.sh
```

### C4 Panel Center

<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/c4-panel-center.svg" alt="C4 Panel Center: primeiras versões beta 4.0.0 em breve" width="560">

</div>

## 🛡️ Princípios

Todas as ferramentas seguem as mesmas três regras:

1. **Mostrar antes de mexer.** O plano aparece na tela, com `--dry-run` e confirmação.
2. **Sempre dar jeito de voltar atrás.** Backup, desfazer e rollback automático.
3. **Nunca travar o boot.** O gancho de boot espera o sistema e sempre termina com `exit 0`.

## 🤝 Participe

Tem um Android velho com root na gaveta? Rode `hl-diag`, leia o relatório (ele já sai filtrado) e abra um **[relato de aparelho](https://github.com/C4-Labs/headless-lab/issues/new/choose)**. É assim que o catálogo de apps e a leitura de bateria passam a funcionar no seu modelo.

Também ajuda: [abrir uma issue](https://github.com/C4-Labs/headless-lab/issues), melhorar a [documentação](https://c4labs.fefeh.fun) ou dar uma ⭐ no [repositório](https://github.com/C4-Labs/headless-lab) para ele chegar em mais gente.

## 👥 Quem faz

- **[Renato](https://github.com/Renato-dev1)**: criador e mantenedor do headless-lab.
- **Fefeh**: documentação e site.

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/divider.svg" alt="" width="100%" height="6">

## 🇺🇸 In English

<details>
<summary><b>Read in English</b></summary>

<br>

**C4 Labs** builds open, safe and reversible tools that turn old Android phones into 24/7 headless servers (Termux + Magisk).

- **[headless-lab](https://github.com/C4-Labs/headless-lab)** (MIT): 11 tools for app debloating with risk levels (`appctl`), swap/ZRAM (`createswap`), battery and temperature (`battery`), touch and screen control, Discord telemetry with a local web panel (`labpulse`) and a privacy-filtered device report (`hl-diag`). Docs in English and Portuguese: [c4labs.fefeh.fun](https://c4labs.fefeh.fun).
- **C4 Panel Center**: first **4.0.0 beta** releases coming soon.

Every tool follows three rules: **show the plan before touching anything**, **always leave a way back**, and **never block the boot**.

Have an old rooted phone? Run `hl-diag` and open a [device report](https://github.com/C4-Labs/headless-lab/issues/new/choose).

</details>
