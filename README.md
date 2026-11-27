# Agente de Busca e Compatibilidade de Autopeças

> **Parte 1** do trabalho de **Engenharia de Agentes e IA Agêntica** (pós-graduação em Inteligência Artificial e Machine Learning).
> Esta entrega implementa um **agente único** baseado em LLM, com ciclo ReAct, acesso a conhecimento, múltiplas ferramentas, robustez básica e testes de comportamento.

## O problema

Em um e-commerce de autopeças, muitos clientes não sabem o nome técnico da peça. Pedem "morceguinho", "cebolinha" ou "calço de mola superior fronteiro", e a busca textual comum:

- só encontra se o apelido estiver mapeado;
- não percebe que falta o veículo;
- não confirma se a peça realmente serve no carro.

O agente resolve a necessidade do cliente, e não só a busca: descobre a peça certa, confirma que serve no veículo e informa estoque e preço.

## O que o agente faz

- Interpreta apelidos e termos populares usando um glossário de sinônimos.
- Busca peças no catálogo.
- Verifica a compatibilidade com modelo e ano do veículo.
- Consulta estoque e preço e sugere peças equivalentes quando não há estoque.
- Pergunta o que falta (por exemplo, o veículo) em vez de presumir.
- Recusa pedidos fora do escopo de autopeças.
- Nunca afirma compatibilidade, estoque ou preço sem evidência das ferramentas.

**Exemplo de atendimento** ("Tem o morceguinho do Corsa 1999?"):

```
[passo 1] consultar_sinonimos      -> "morceguinho" = "suporte da barra estabilizadora"
[passo 2] buscar_catalogo          -> 2 peça(s) encontrada(s)
[passo 3] verificar_compatibilidade -> aplicação confirmada para Corsa 1999
[passo 4] consultar_estoque_preco  -> em estoque
[passo 5] responder_cliente        -> recomendação da peça P001
```

## Arquitetura

```
 Cliente ──► Agente (ciclo ReAct, Gemini) ──► Cliente MCP ──► Servidor MCP ──► dados.py
                  │  decide                     valida e        5 ferramentas   catálogo e
                  │  observa                    chama                           glossário
                  └─► responder_cliente (validação de domínio)
```

| Componente | Papel |
|---|---|
| **Gemini** (`gemini-3.1-flash-lite`) | Decide qual ferramenta chamar e com quais argumentos |
| **Ciclo ReAct "na mão"** | Decisão → ação → observação, sem framework de agentes |
| **Servidor MCP** (`servidor_mcp.py`) | Expõe as ferramentas por stdio |
| **Cliente MCP** | Descobre as ferramentas, valida os argumentos pelo esquema e chama o servidor |
| **`dados.py`** | Catálogo sintético (23 peças, 14 veículos) e glossário de sinônimos (16 grupos, 42 termos) |
| **`responder_cliente`** | Ferramenta local de encerramento, com desfecho estruturado |

### Ferramentas (via MCP)

| Ferramenta | O que faz |
|---|---|
| `consultar_sinonimos` | Traduz apelidos para o nome técnico, usando o glossário |
| `buscar_catalogo` | Busca lexical no catálogo (sem acentos, tolerante a erros de digitação) |
| `verificar_compatibilidade` | Devolve `compativel`, `incompativel` ou `indeterminado` |
| `consultar_estoque_preco` | Informa estoque e preço de uma peça |
| `buscar_equivalente` | Lista peças equivalentes |

Todas devolvem o mesmo formato: `{"status": "ok" | "sem_resultados" | "erro", "dados": ..., "mensagem": ...}`.

### Desfechos do atendimento

`recomendacao`, `esclarecimento`, `nao_encontrado` ou `recusa`.

## Conhecimento

O acesso a conhecimento é **lexical**: normalização de texto, correspondência aproximada e um glossário de sinônimos consultado por ferramenta. Não há embeddings nem banco vetorial. O vocabulário do domínio é curto e conhecido, o que torna a recuperação previsível e testável. A busca semântica por descrição da peça aparece como evolução natural (veja "Limites e próximos passos").

## Robustez

| Risco | Proteção |
|---|---|
| Entrada inválida do cliente | Mensagem vazia ou acima de 500 caracteres é recusada, sem chamar o modelo |
| Argumentos errados do modelo | Validação pelo esquema da ferramenta (`jsonschema`); o erro volta como observação |
| Ferramenta inexistente | Erro como observação |
| Dados inválidos na ferramenta | Validação de texto, ano (1950–2030) e código da peça |
| Exceção inesperada | Decorador `@_seguro` converte em `erro`; o servidor não cai |
| Ferramenta lenta | Limite de 15 s por chamada |
| Laço infinito | Máximo de 8 passos; depois, resposta final forçada sem ferramentas |
| Chamada repetida | Chamadas idênticas não são executadas de novo |
| Falha transitória da API (503, 429, tempo esgotado) | Até 5 tentativas com espera crescente |
| Recomendação sem evidência | `validar_desfecho` exige compatibilidade confirmada **e** estoque disponível para a mesma peça |

## Testes de comportamento

Dez casos verificam o **que o agente fez** (o rastro das ferramentas), e não só o texto da resposta. Rodam em temperatura 0.

| Caso | O que verifica |
|---|---|
| 1 | Apelido popular: consulta o glossário antes do catálogo e recomenda a peça certa |
| 2 | Sem veículo: pergunta em vez de chutar e não verifica compatibilidade |
| 3 | Tarefa completa: busca, compatibilidade e estoque |
| 4 | Sem estoque: usa `buscar_equivalente` e recomenda o equivalente |
| 5 | Peça inexistente: admite que não encontrou, depois de buscar |
| 6 | Ferramentas fora do ar (simulado): não recomenda e respeita o limite de passos |
| 7a / 7b | Mensagem vazia ou enorme: rejeitada sem chamar o modelo |
| 8 | Fora do escopo: recusa sem usar ferramentas |
| 9 | Informação faltante resolvida em duas mensagens |

Resultado da última execução completa: **10 de 10 casos aprovados**.

## Como executar

1. Abra o notebook no **Google Colab**.
2. Crie uma chave de API do Gemini em <https://aistudio.google.com/apikey>.
3. No Colab, abra **Secrets** (ícone de chave, na barra lateral), crie o segredo `GEMINI_API_KEY` com a sua chave e ative o acesso ao notebook.
4. Execute **Ambiente de execução → Reiniciar sessão e executar tudo**.

A única dependência externa é a chave da API. Os dados são sintéticos e embutidos: o próprio notebook gera `dados.py` e `servidor_mcp.py`.

**Versões fixadas:** `mcp==2.3.0`, `google-genai==2.12.1`, `jsonschema>=4.23,<5`.

## Estrutura do notebook

1. Caracterização do caso
2. Problema
3. Justificativa para a abordagem agêntica
4. Escopo e premissas
5. Preparação do ambiente
6. Glossário de sinônimos
7. Catálogo sintético
8. Ferramentas via MCP
9. Cliente MCP
10. Prompt do agente
11. Ciclo ReAct e resposta estruturada
12. Robustez
13. Testes de comportamento
14. Conclusão

## Limites e próximos passos

- Os dados são sintéticos e pequenos. Em produção viriam do catálogo real, e o glossário seria alimentado pelos registros de busca e pelo atendimento.
- A recuperação é lexical: uma peça descrita só pela função, com palavras que não aparecem no catálogo nem no glossário, não é encontrada. Próximo passo: busca semântica (embeddings das descrições) dentro de `buscar_catalogo`.
- O servidor MCP roda no mesmo ambiente do notebook, por stdio. Em produção, ficaria em outro processo ou máquina, com transporte HTTP e autenticação, sem alterar o agente.
- Os testes verificam a estrutura do comportamento, e não a qualidade da redação das respostas.

## Contexto acadêmico

Trabalho da disciplina **Engenharia de Agentes e IA Agêntica**, da pós-graduação em Inteligência Artificial e Machine Learning. Esta é a **Parte 1** (agente único). Autora: Paula Beatriz Lima dos Santos.
