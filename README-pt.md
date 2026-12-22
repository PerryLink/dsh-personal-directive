# dsh-personal-directive

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

[English](README-en.md) | [简体中文](README.md) | Português

**Framework de plugin de prompt de repositório para DeepSeek Harness com um botão ao vivo de ativar/desativar na barra superior e uma diretiva neutra de espaço reservado que você substitui pela sua.**

> ⚠️ **Aviso de retirada (`2026-09-13`)**: Este projeto foi retirado do ecossistema DSH e não participa mais de nenhuma listagem de catálogo. Trata-se de um derivado independente em edição de framework de [`Minglink/dsh-infinite-gen-1`](https://github.com/Minglink/dsh-infinite-gen-1) que não distribui nenhum texto de prompt original do projeto de origem.

![dsh-personal-directive live toggle in the DeepSeek Harness Web UI title bar](docs/assets/dsh-personal-directive-hero-real.png)

<!-- automd:compat -->
DSH `>=0.3.0-rc.4 <0.4.0-0` · Node `>=24.9.0 <25` · Apache-2.0 · Web title-bar toggle
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> Downloads acumulados no npm: **3,489** (2026-09-03 a 2026-12-21, [API oficial](https://api.npmjs.org/downloads/point/2026-09-03:2026-12-21/dsh-personal-directive); contagem bruta do npm incl. CI/espelhos/bots)
<!-- /automd:npm-downloads -->

## Visão geral

`dsh-personal-directive` fornece a estrutura de plugin para injeção de diretiva no prompt do sistema, a ferramenta `personal_directive_profile` e um botão ao vivo na barra de título da Web UI, substituindo o texto de prompt original por um espaço reservado neutro (`prompts/personal-directive.md`) que você personaliza localmente.

Alternar o botão da barra de título ativa ou desativa a injeção em tempo real pela API de execução sem desinstalar o plugin nem modificar a configuração do perfil.

## Início rápido

Instale a partir do GitHub no seu perfil `web`:

```powershell
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

Reinicie o `dsh web` completamente e abra `http://127.0.0.1:3080`. O botão aparece na barra de cabeçalho da sessão; personalize `prompts/personal-directive.md` em sua cópia local para injetar sua própria diretiva.

## Recursos principais

- **Botão ao vivo na barra de título web**: Montado em `conversation.session.header.actions` (ordem `1010`) para ativar ou desativar a injeção de diretiva em tempo de execução.
- **Desativação não destrutiva**: Desativar mantém o plugin instalado e deixa os manifestos do perfil intactos, emitindo uma seção de prompt vazia para os turnos seguintes.
- **Framework de espaço reservado neutro**: Distribui um `prompts/personal-directive.md` neutro sem conteúdo de prompt do projeto de origem.
- **Ferramenta de inspeção de perfil**: Registra `personal_directive_profile` (contraparte de edição framework de `infinite_gen1_profile`).
- **Portas de contrato do host e Typert**: Inclui `pnpm run harness:check` para verificar exportações de símbolos de UI do host e conformidade com o codec Typert.

## Como funciona

![dsh-personal-directive workflow diagram](docs/assets/dsh-personal-directive-flow.svg)

1. **Registro de servidor e cliente**: `index.js` gerencia a montagem da seção de prompt e o estado `enabled` em memória; `lib/client.js` monta o botão de alternância na barra de cabeçalho.
2. **Alternância de estado em tempo de execução**: Clicar no botão inverte o estado em memória pelo endpoint de execução para que os turnos seguintes do modelo incluam ou omitam `prompts/personal-directive.md`.
3. **Verificações de contrato**: `scripts/check-client-contract.mjs` e `scripts/check-typert-codec.mjs` validam a compatibilidade com a versão de destino do host DSH.

## Comandos, ferramentas e interface

| Superfície | Nome | Finalidade |
| --- | --- | --- |
| Botão da Web UI | Alternador de diretiva na barra de título | Montado em `conversation.session.header.actions` (ordem `1010`) para alternar a injeção de prompt |
| Ferramenta de agente | `personal_directive_profile` | Expõe metadados do perfil de diretiva ativo |
| CLI de verificação | `pnpm run harness:check` | Executa portas de sintaxe, contrato de cliente do host e codec Typert |

Consulte [docs/configuration.md](docs/configuration.md) para todos os detalhes.

## Configuração

Nenhuma chave de configuração Schemastery é necessária. Edite `prompts/personal-directive.md`, reempacote ou vincule localmente e reinicie o `dsh web` para aplicar as alterações. Consulte [docs/configuration.md](docs/configuration.md).

## Limites de segurança, permissões e limitações conhecidas

- **Somente local, zero rede**: Lê `prompts/personal-directive.md` do diretório de instalação local com zero requisições de rede de saída.
- **Alternador não persistente**: `enabled` reside na memória do processo do plugin e retorna para `true` quando `dsh web` é reiniciado.
- **Respeita as políticas do host**: Não altera pesos do modelo nem contorna políticas de segurança e permissões de ferramentas do host DSH ou do provedor.
- **Retirado de catálogos**: Não participa mais de diretórios oficiais ou comunitários de plugins desde `2026-09-13`.

## Compatibilidade

- **DeepSeek Harness**: `>=0.3.0-rc.4 <0.4.0-0` (perfil `web`)
- **Node.js**: `>=24.9.0 <25`
- **Dependências peer**: React `^18.0.0 || ^19.0.0` e pacotes DSH Web Client

## Extensões e uso avançado

- **Empacotamento local personalizado**: Edite `prompts/personal-directive.md`, execute `npm pack` e instale com `dsh plugin --profile web add ./dsh-personal-directive-<version>.tgz`.
- **Verificação manual**: Confirme que `personal-directive` aparece em `dsh --profile web --dump-config` e procure por `# Personal Directive` no rastreamento do prompt do sistema da sessão.

## Perguntas frequentes

**Desligar o botão desinstala o plugin ou edita `package.json`?**
Não. Ele apenas altera `enabled` em memória para `false` para que as requisições seguintes omitam a seção da diretiva.

**Por que o botão volta para Ligado após reiniciar `dsh web`?**
O estado do botão é mantido intencionalmente na memória do processo e não é gravado em disco.

**Este repositório distribui o texto original do prompt de `dsh-infinite-gen-1`?**
Não. `prompts/personal-directive.md` é um espaço reservado neutro que você substitui por suas próprias instruções.

## Ecossistema e interoperabilidade

`dsh-personal-directive` foi criado dentro da suíte de plugins PerryLink para DeepSeek Harness e posteriormente foi retirado das listagens de catálogo. Consulte [docs/family.md](docs/family.md) para o catálogo da família de plugins PerryLink.

## Desenvolvimento e licença

```bash
pnpm run harness:check
pnpm test
```

Licenciado sob a Licença [Apache-2.0](LICENSE).

<!-- automd:footer -->
