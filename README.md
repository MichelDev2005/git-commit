# Git Commit

[English](README.en.md) · [Contribuir](CONTRIBUTING.md) · [MIT](LICENSE)

Uma skill para Codex e Claude Code que lê o diff e escreve commits em português brasileiro ou inglês. Você pode pedir só uma sugestão, criar um commit local ou autorizar o envio ao remoto.

| pt-BR | en |
| --- | --- |
| `feat(auth): adiciona login por biometria` | `feat(auth): add biometric login` |
| `fix(cart): evita cobrança duplicada` | `fix(cart): prevent duplicate charges` |
| `update(api): ajusta o limite de requisições` | `update(api): adjust the request limit` |
| `core: centraliza a inicialização dos módulos` | `core: centralize module initialization` |

## Instalação

Com Git instalado, execute no terminal a linha do seu agente. Os comandos funcionam em PowerShell e Bash. Para usar os dois agentes, execute ambas as linhas.

```sh
git clone https://github.com/MichelDev2005/git-commit.git "$HOME/.agents/skills/git-commit"
git clone https://github.com/MichelDev2005/git-commit.git "$HOME/.claude/skills/git-commit"
```

A primeira linha instala no **Codex** e a segunda no **Claude Code**. Se a pasta já existe, confira o conteúdo antes de instalar. Para atualizar um clone, execute `git pull --ff-only` na pasta dele. Abra uma nova sessão do agente. Se estiver migrando de `git-commit-ptbr`, retire a versão antiga do diretório de skills para evitar ativações duplicadas.

## Primeiro uso

No chat do agente, escolha um padrão. Se pular essa etapa, a skill pergunta o idioma antes do primeiro commit. Esses comandos são pedidos ao agente, não comandos do terminal.

| Ação | Codex | Claude Code |
| --- | --- | --- |
| Usar português por padrão | `$git-commit config pt-BR` | `/git-commit config pt-BR` |
| Usar inglês por padrão | `$git-commit config en` | `/git-commit config en` |
| Consultar preferências | `$git-commit config` | `/git-commit config` |
| Inglês neste projeto | `$git-commit config --local en` | `/git-commit config --local en` |
| Voltar ao padrão global | `$git-commit config --local --unset` | `/git-commit config --local --unset` |
| Limpar padrão global | `$git-commit config --global --unset` | `/git-commit config --global --unset` |
| Criar commit local | `$git-commit` | `/git-commit` |
| Inglês só desta vez | `$git-commit --lang en` | `/git-commit --lang en` |

A escolha pontual tem prioridade sobre a local, que tem prioridade sobre a global. Os dois agentes compartilham a chave Git `commitSkill.language` quando usam o mesmo ambiente. A configuração local fica no clone e não acompanha o push. A skill também aceita `pt_BR`.

## Do diff ao envio

1. Peça `$git-commit apenas sugira uma mensagem para o diff` para revisar o título sem alterar o índice.
2. Use `$git-commit` para criar o commit. A skill prioriza o que já foi preparado com `git add`, verifica o diff e informa o hash e as pendências.
3. Para enviar, peça explicitamente, por exemplo, “faça push deste commit para origin/main”. Confira se esse é o destino desejado.

**O push exige autorização explícita para cada envio.** Essa é uma instrução ao agente. A skill não instala hooks nem bloqueia comandos executados fora dela.

Veja os tipos aceitos, o tratamento de mudanças incompatíveis e as regras de segurança em [SKILL.md](SKILL.md). Projetos com validação de commits podem restringir tipos adicionais como `core` e `update`.

Inspirada na [skill git-commit do GitHub Awesome Copilot](https://github.com/github/awesome-copilot/blob/main/skills/git-commit/SKILL.md).
