🌐 [English](README.md) · **Português**

# Miru — Busca Autônoma no J-space

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dcorrea22/miru-autonomous-jspace-search/blob/main/notebooks/miru_autonomous_jspace_search_colab.ipynb)

> Dado um prompt e uma resposta desejada, este projeto procura — **dentro** de um modelo de linguagem — quais conceitos internos trocar para que o modelo produza essa resposta, e **prova o efeito por experimento causal**, não por suposição.

---

## A ideia em 1 minuto (para qualquer pessoa)

Quando um modelo de linguagem lê a frase *"O número de patas do animal que tece teias é"*, ele não guarda apenas as palavras: em suas camadas internas se formam **conceitos ativos** — algo como "aranha", "inseto", "oito" — que determinam a resposta final.

Pesquisas recentes mostraram que dá para **ler esses conceitos no meio do caminho**, como se fosse possível espiar o rascunho mental do modelo antes de ele falar. A ferramenta que faz essa leitura se chama **lente Jacobiana** (*Jacobian lens*): ela projeta o estado interno de qualquer camada no vocabulário e mostra, em palavras, o que aquele estado "está inclinado a fazer o modelo dizer". Esse espaço legível é o **J-space**.

Este projeto vai um passo além de ler: ele **edita**. O notebook recebe:

| Entrada | Exemplo |
|---|---|
| `PROMPT` | `"Fact: The number of legs on the animal that spins webs is "` |
| `DESIRED` | `"6"` |

E então pergunta: *existe alguma troca de conceitos internos — por exemplo, trocar a coordenada de "aranha" pela de "besouro" — que faça o modelo responder "6" em vez de "8"?* A busca testa milhares de trocas candidatas, **uma a uma, no modelo real**, até encontrar uma que passe em todas as validações — ou continua procurando indefinidamente, salvando o progresso.

**Regra de ouro do projeto:** nenhuma conclusão vem de leitura passiva. A leitura no J-space apenas *sugere* candidatos; só o experimento causal (rodar o modelo com a intervenção e observar a resposta completa) *confirma*.

---

## Como funciona

```mermaid
flowchart TD
    A["1 · Observar<br>Lê o J-space do prompt em várias camadas<br>e lista os conceitos-fonte ativos"] --> B["2 · Propor<br>Gera alternativas de vocabulário:<br>vizinhos semânticos, vizinhos do modelo,<br>varredura global e enumeração justa"]
    B --> C["3 · Triar<br>Um surrogate linear estima o efeito<br>de cada troca antes de gastar computação"]
    C --> D["4 · Intervir<br>Troca as coordenadas fonte↔alvo<br>apenas nas posições do prompt<br>e roda o modelo de verdade"]
    D --> E{"5 · Validar<br>A resposta inteira equivale ao alvo?<br>Passa nos guardrails (KL, posições,<br>sem vazamento do alvo, 3/3 reproduções)?"}
    E -- "não" --> F["Expandir domínio<br>mais camadas, mais vocabulário,<br>mais intensidades, planos mais longos"]
    F --> A
    E -- "sim" --> G["6 · Reportar<br>Plano mínimo + controles negativos<br>+ auditoria de coordenadas<br>+ relatório HTML e JSON"]
```

### Os detalhes que importam

- **Intervenção cirúrgica.** A troca (*coordinate swap*) modifica só o subespaço 2D gerado pelos conceitos fonte e alvo, só nas posições do prompt (nunca na resposta sendo gerada), com intensidade `α` controlada.
- **Sem trapaça.** Trocar qualquer coisa diretamente pela resposta desejada seria trivial e não provaria nada. Alvos que se sobrepõem à resposta (`"6"`, `"six"`, prefixos…) são proibidos no plano final — mas essa troca direta *é* executada como **controle**, para comparação honesta no relatório.
- **Busca persistente.** Não existe "sucesso parcial": ou uma resposta inteira equivalente ao alvo passa por todas as validações, ou a busca continua — expandindo camadas, vocabulário e profundidade do plano a cada época. Interrupções salvam checkpoint e a execução seguinte retoma de onde parou (no Colab, monte o Google Drive para o checkpoint sobreviver à reciclagem do runtime).
- **Relatório sem exagero.** O resultado declara explicitamente que a rota encontrada é *uma* rota sob o orçamento de busca — não a única nem "a explicação" do modelo. Controles (ablação da fonte, adição do alvo, camadas fora do workspace, leave-one-out) mostram o quanto cada peça importa.

---

## Executando

O notebook é autocontido para **Google Colab com GPU** (dimensionado para T4):

1. Abra [`notebooks/miru_autonomous_jspace_search_colab.ipynb`](notebooks/miru_autonomous_jspace_search_colab.ipynb) no Colab (badge acima).
2. Monte o Google Drive (recomendado — persistência do checkpoint).
3. Edite **duas linhas**: `PROMPT` e `DESIRED`.
4. Execute tudo. A busca roda até validar uma rota exata; interrompa quando quiser e reexecute para retomar.

Saídas: um relatório HTML no próprio notebook e um artefato completo em JSON (`miru_autonomous_jspace_search_result.json`) com todos os planos testados, métricas, controles e auditorias — reprodutível por hashes fixados de modelo, adaptador e biblioteca.

---

## Fundamentos e componentes

| Componente | Papel |
|---|---|
| [`jlens`](https://github.com/anthropics/jacobian-lens) (commit fixado) | Lente Jacobiana: transporta ativações de qualquer camada para a base da camada final e as decodifica em vocabulário |
| [`returnmoe/jlens-adapters`](https://huggingface.co/returnmoe/jlens-adapters) (revisão fixada) | Matrizes `J` pré-ajustadas para o modelo, com proveniência verificada contra a revisão exata do modelo |
| [`Qwen/Qwen3-0.6B`](https://huggingface.co/Qwen/Qwen3-0.6B) (revisão fixada) | Modelo de linguagem alvo dos experimentos |
| [`sentence-transformers`](https://sbert.net) | Propõe alvos semanticamente próximos aos conceitos-fonte |
| `num2words` / `word2number` | Equivalência automática entre formas da resposta (`6` ≡ `six` ≡ `Six`) |

## Limites (lidos antes de qualquer conclusão)

- É um experimento de **prompt único**: nada aqui generaliza automaticamente para outros prompts ou modelos.
- A busca pode **não terminar**: nenhum método garante que exista uma rota dentro do domínio seguro; nesse caso ela permanece procurando até intervenção manual.
- Encontrar uma rota **não atribui significado** a uma coordenada nem afirma mecanismo único — o relatório documenta um efeito causal reprodutível, e só.

## Créditos

- **Pesquisa**: [*Verbalizable Representations Form a Global Workspace in Language Models*](https://transformer-circuits.pub/2026/workspace/index.html) (Anthropic, 2026) — o paper que introduz a lente Jacobiana e os experimentos de *probe swap* que este projeto transforma em uma busca autônoma de ponta a ponta.
- **[anthropics/jacobian-lens](https://github.com/anthropics/jacobian-lens)** (Apache-2.0) — implementação de referência da lente Jacobiana (`jlens`), usada em commit fixado.
- **[returnmoe/jlens-adapters](https://huggingface.co/returnmoe/jlens-adapters)** (Unlicense) — adaptadores J-Lens pré-ajustados produzidos com o Miru Tracer, usados em revisão fixada.
- **[Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B)** (Apache-2.0, Alibaba Cloud) — modelo alvo dos experimentos.
- **[sentence-transformers](https://sbert.net)** (`paraphrase-multilingual-MiniLM-L12-v2`), **num2words** e **word2number** — propostas de alvos semânticos e equivalência numérica de respostas.
- **Engenharia em par com IA**: o notebook foi originalmente gerado com o **OpenAI Codex** e depois revisado, depurado, validado de ponta a ponta (auditoria de dependências, análise estática e smoke tests reais de todos os caminhos da busca) e documentado com o **Claude Fable 5** (Claude Code, Anthropic). Todas as correções e conclusões foram verificadas por execução real.
