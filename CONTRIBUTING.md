# Como contribuir / Contributing

Aceitamos issues e pull requests em português ou inglês. Issues and pull requests are welcome in either language.

1. Faça um fork e crie uma branch a partir de `main`.
2. Descreva o problema com um diff fictício, o pedido ao agente e o resultado esperado. Remova dados privados, tokens e caminhos pessoais.
3. Edite [SKILL.md](SKILL.md). Se mudar comandos, atualize os dois READMEs e os exemplos.
4. Execute `git diff --check`. Teste em um repositório descartável sem remoto e informe o agente e os resultados no PR.

## Roteiro de teste

| Cenário | Resultado esperado |
| --- | --- |
| Sem configuração, sem opção pontual | Pergunta o idioma antes de preparar arquivos |
| Global pt-BR e local en | Resumo e corpo em inglês |
| Mesmo projeto com --lang pt-BR | Uma mensagem em português, preferência local intacta |
| config --local --unset | Volta ao padrão global sem criar commit |
| config fr | Recusa o valor sem alterar preferências |
| Pedido de sugestão com arquivo parcialmente preparado | Índice e HEAD permanecem iguais |
| Pedido de commit sem autorização de envio | Commit local e nenhum push |

Para isolar o teste, aponte `GIT_CONFIG_GLOBAL` para um arquivo temporário em uma sessão de terminal separada e inicie o agente nela. Não use credenciais reais nos exemplos.

**English:** Fork from `main`, keep changes focused and update both READMEs. Test in a disposable repository with no remote and a temporary `GIT_CONFIG_GLOBAL` file. Cover first use, language precedence, invalid input, partial staging and local-only commits. Include sanitized prompts and observed results in your PR.
