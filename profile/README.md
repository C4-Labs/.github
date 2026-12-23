<div align="center">

[![pt](https://img.shields.io/badge/-🇧🇷_Português-3dff9a?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.md) [![en](https://img.shields.io/badge/-🇺🇸_English-0b1220?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.en.md) [![es](https://img.shields.io/badge/-🇪🇸_Español-0b1220?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.es.md)

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/banner.svg" alt="C4 Labs: ferramentas abertas para transformar Android velho em servidor" width="100%">

<br>

[![headless-lab](https://img.shields.io/github/v/release/C4-Labs/headless-lab?style=for-the-badge&label=headless-lab&color=3dff9a&labelColor=0b1220&logo=android&logoColor=3dff9a)](https://github.com/C4-Labs/headless-lab/releases/latest)
[![Documentação](https://img.shields.io/badge/docs-c4labs.fefeh.fun-f472b6?style=for-the-badge&logo=materialformkdocs&logoColor=white&labelColor=0b1220)](https://c4labs.fefeh.fun)
[![Licença MIT](https://img.shields.io/github/license/C4-Labs/headless-lab?style=for-the-badge&color=8b98a5&labelColor=0b1220)](https://github.com/C4-Labs/headless-lab/blob/master/LICENSE)

</div>

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/divider.svg" alt="" width="100%" height="6">

Ferramentas abertas para transformar **Android antigo em servidor headless**: Termux, root (Magisk ou KernelSU), pouca RAM e muito cuidado com o que pode dar errado.

O celular parado na gaveta ainda tem CPU, RAM, Wi-Fi e uma bateria que funciona como nobreak. Só falta tirar a interface do caminho, e fazer isso **sem medo de quebrar o aparelho**.

## 🧪 Projetos

### [headless-lab](https://github.com/C4-Labs/headless-lab)

Apps, ZRAM/swap, bateria, touch e tela para o dia a dia de um servidor em um celular. **11 ferramentas**, documentação em português, inglês e espanhol, licença MIT.

<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/terminal.svg" alt="Termux · Galaxy A03 Core" width="640">

<sub>Saídas reais do Galaxy A03 Core, resumidas para caber.</sub>

</div>

- `appctl`: central de apps, com risco em cada item, pacotes críticos bloqueados, backup e `--restore`
- `createswap`: swap e ZRAM com plano na tela, trava de RAM, rollback e restauração no boot
- `battery`: bateria completa, com temperatura de várias fontes
- `touch-ctl`, `screen-state` e `screen-toggle`: touch e tela sob controle, inclusive para scripts
- `labpulse`: telemetria no Discord, alertas e painel web local
- `hl-diag` e `hl-env`: relatório filtrado e detecção do aparelho
- `user-list` e `fk-ctl`: usuários do Android e identidade do Termux

```bash
git clone https://github.com/C4-Labs/headless-lab.git
cd headless-lab && ./install.sh
```

### 📱 Aparelhos testados

| Aparelho | Android | Root |
|---|---|---|
| Galaxy A03 Core | 13 Go | Magisk |
| Redmi Note 12 4G | 13 · MIUI 14 | KernelSU |
| Galaxy J7 Prime | 8.1 · Havoc OS | Magisk |

A próxima versão está em **beta** no `master`: veja o [changelog](https://github.com/C4-Labs/headless-lab/blob/master/CHANGELOG.md).

### C4 Panel Center

<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/c4-panel-center.svg" alt="C4 Panel Center 4.0.0 beta" width="560">

</div>

Primeiras versões beta 4.0.0 em breve.

## 🛡️ Princípios

1. **Mostrar antes de mexer.** O plano aparece na tela, com `--dry-run` e confirmação.
2. **Sempre dar jeito de voltar atrás.** Backup, desfazer e rollback automático.
3. **Nunca travar o boot.** O gancho de boot espera o sistema e sempre termina com `exit 0`.

## 🤝 Participe

Tem um Android velho com root? Rode `hl-diag` e abra um **[relato de aparelho](https://github.com/C4-Labs/headless-lab/issues/new/choose)**. Também ajuda [abrir uma issue](https://github.com/C4-Labs/headless-lab/issues), melhorar a [documentação](https://c4labs.fefeh.fun) ou dar uma ⭐.

## 👥 Quem faz

- **[Renato](https://github.com/Renato-dev1)**: criador e mantenedor do headless-lab.
- **Fefeh**: documentação e site.

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/divider.svg" alt="" width="100%" height="6">
